In order to contribute to the project, create a [pull request](https://github.com/unibas-dmi-hpc/SPH-EXA_mini-app/pulls) to merge your changes to the code.

# Continuous integration
Whenever you open a pull request on github,
[.gitlab/gitlab-ci.yml](https://github.com/unibas-dmi-hpc/SPH-EXA_mini-app/blob/develop/.gitlab/gitlab-ci.yml)
will trigger a pipeline on CSCS gitlab server. 
After building and running all the steps of pipeline, gitlab will report back to github the status of the tests, in this case a success:

![CI on Piz Daint: step1](img/ci_1.png)

Clicking on the icon next to the git commit on the pull request page will take you to the `details` of the gitlab pipeline:

![CI on Piz Daint: step2](img/ci_2.png)

In gitlab, you can inspect each step of the pipeline and find out what has happened (in this case, all the steps have passed):

![CI on Piz Daint: step3](img/ci_3.png)

If 1 or more tests fail, the failure probably comes from the changes that you have made to the code. You must fix the code and push another commit _before_ merging the pull request. The new commit will trigger a new pipeline. When all the tests pass, the pull request can be merged (if approved).