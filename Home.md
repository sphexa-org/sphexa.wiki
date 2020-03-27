
## Code structure

SPH-EXA is a Smoothed Patricle Hydrodynamics code in 3D. It implements a few physicall scenarios, referred below as testcases.

Code is structured as follows:

```
    include/ - folder containing all sph functions, utilities and helpers that are shared between all testcases.__
    src/ - folder containing testcases__
    src/testcase/ - folder containing testcase main function and other testcase specific functions, like reading input data from file__
```

    Each testcase is compiled separately and therefore there is a main function for each testcase.

    The main testcase file, i.e. src/sqpatch/sqpatch.cpp can be divided into a 4 main parts.
    1. Reading command line arguments
    2. Reading from file or generating input for a testcase
       As a result of this step, object of class ParticleData is created. That object holds all particles data and it's served as an input and output in all 
       sph and domain distribution functions
    3. Running a loop for s iterations (time-steps)
       Essential part of each sph testcase. It can be divided into following steps
        - Domain distribution
        - Map particles in 3D to an Octree (buildTree)
        - Find neighbors of each particle
        - Call sph functions calculating physics i.e. computeDensity, computeMomentumAndEnergy
        - Update positions of all particles
        - (Optionally) Dump particle data to file
    
## SPH functions design
    
    Each function takes a two parameters: TaskList and Dataset objects. 
    TaskList is a list of Task objects, which is used to determine which particle indexes should be calculated in the particular function call.
    Dataset contains data for all particles.
    
## Octree, global part of Octree and domain distribution
    
    3D space is mapped to an Octree in SPH-EXA. The octree is used to perform some sph calculations (such as sph::findNeighbors) as well as to do a domain disctibution across MPI ranks.
    
    Octree is divided into two parts, the global and local one. The global part of the octree is known to all MPI ranks in terms of structure, but not in terms of data. This tree is used in domain distribution to assign MPI ranks to the tree nodes. When MPI ranks are assigned, the data exchange happen. If rank was assigned to the particular tree node, it will receive all particle data belonging to that node. If the node was not entirely assigned to the MPI rank, the assignee value will be equal to -1. It's an indication that this tree node is shared between at least two MPI ranks. This assumption is later used in calculating gravity in the distributed manner, see description below. 
    
    Global tree nodes that are shared between more than one MPI rank (Octree::assignee equals to -1)
    
    It's important to calculate gravity contributions from the shared tree nodes only once. Hence remoteGravityTreeWalks function will skip calculating contribution from the tree nodes that have assignee equal to -1, becaouse those were calculated during the self gravity calculations.
    This assumption is also used in the build global gravity tree phase (function sph::buildGlobalGravityTree). It's needed to synchronize gravity parameters only in the tree nodes that are shared. Only this and local tree nodes will be used to calculate gravity in the self gravity calculation phase. Hence the function sph::buildGlobalGravityTree has to be called before sph::gravityTreeWalk for MPI runs. If given particle needs contribution from the tree node that is assigned to other MPI rank, that particle will be send to that MPI rank with request to calculate contribution there.
    
## Writing a testcase
 - add new folder in src/ . Note the folder name must be a testcase name. This name will be used later to determine the testcase in the build phase  
   If the test uses gravity, add its name to Makefile to line stating :
        ifeq ($(TESTCASE),evrard)
	        TESTCASE_FLAGS = -DGRAVITY
        endif

 - FileReader
     - FileW
# Reading input
# Writing output
## Gravity calculations
    
    Gravity is calculated using an Octree (GravityOctree class). Each particle is traversing the tree recursively and calculates the gravity contribution of the each* of the tree nodes (function sph::gravityTreeWalk).
    
    * Not exatcly each node. If the node is far away in space, the particle will treat this node as a point and will not go down to it's child tree nodes.
    
    In order to perform gravity calculations, the Domain object must be created with template parameter of GravityOctree.
    Thanks to that, the octree will be build with additional parameters per node, which will be used later to calculate gravity contributions in the sph::gravityTreeWalk function.

    Summing up, to calculate gravity in the testcase, following steps are needed:
        0. ensure that you build the code with -DGRAVITY compile flag 
        1. pass a GravityOctree class as a template parameter to Domain class
        Then for every iteration (time-step) in the testcase:
        2. In the main iteration loop: call function sph::gravityTreewalk
       
    The steps above will only work for non-MPI versions of the code. To be able to calculate gravity in a distributed manner, additionnal steps are needed.
    
    Distributed gravity calculations
    
    The Octree in SPH-EXA is divided into two parts, the global and the local one. The global part, referred as a Global Octree or Global Gravity Octree is known to all computing nodes (MPI ranks) in terms of structure. (see section explaining this two trees in details)
    
    Every compute node has data of only it's particles and it's neighbors. Gravity is a global force, therefore one node will need to calculate the gravity contribution not only from data it contains, but from some other nodes, or even all other nodes in the worst case. 
    
    The first step is to buid Global Gravity tree (function sph::buildGlobalGravityTree). This step is needed to synchronize the gravity parameters of Global part of the tree with all the nodes. Every node needs to have the same gravity parameters in the tree nodes, to be able to correctly distinguish if particle needs gravity contribution from other node.
    
    If the particle during calculations in the sph::gravityTreeWalk function needs information from other node to perform calculations, this particle is marked as a particle to send to that node, to peform gravityTreewalk there again and gather back the needed data. Hence the gravityTreeWalk calculations are divided into two parts, gravityTreewalk for particles that are in the node (self Gravity) and gravityTreewalk for paricles that other nodes request (remote or foregin particles gravityTreeWalk). 
    
    The sph::gravityTreeWalk function returns a rank to particle indexes map. Each entry in the map contains particle indexes that are needed to send to the rank, to be able to get the gravity contribution from this particular rank.
    This map is then used as a parameter to sph::remoteGravityTreeWalks function, where the data exchange happen and additonnal treewalks for foregin particles are performed.
    
    To perform gravity calculations with MPI, two additionnal steps are needed. Building Global Gravity Tree and performing treewalk for remote particles.
        0. ensure that you build the code with `-DGRAVITY` compile flag
        1. pass a `GravityOctree` class as a template parameter to `Domain` class
        Then for every iteration (time-step) in the testcase:
        2. Build GravityOctree (`sph::buildGlobalGravityTree`)
        3. Perform self gravity treewalk (`sph::gravityTreeWalk`)
        4. Perform treewalk for remote particles needing thata from given node (`sph::remoteGravityTreeWalks`)
    
