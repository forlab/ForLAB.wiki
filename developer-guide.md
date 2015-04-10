# Developer Guide

## Required Software

* Microsoft Visual Studio 2010 or above
* Microsoft SQL Server 2005 or above

## Getting latest source code
##### Checkout the latest code
In order to obtain the source code you need to become familiar with Git (see <http://progit.org/book/> ) and Github (see <http://help.github.com/>) and you need to have Git installed on your local machine. You can obtain the source code from Github and start a contributor environment by following the these steps on your local machine:

1. Go to https://github.com/ forlab/ForLAB
2. Select   and choose your own Github account as target
3. Clone the repository on your local machine with the following Git command
     `git clone git@github.com:[USERNAME]/ forlab/ForLAB`
4. When you clone the repository you should see, at least, 2 branches: dev and master. dev is the branch where the team does all the day to day development while master is the branch that is always up to date with the latest release.
This means, before starting any work, you should switch to the dev branch. You can do so with the following command:
    `git checkout dev`

##### Create bug fixes and features
You can then start to make modifications to the code in your local ForLAB repository. This can be done in your local dev branch or, if you prefer, in a branch out of dev. In the simplest scenario, working directly on dev, you can commit your work with following commands:

1. Add and commit your local changes
     `git commit -a`
2. Push your changes from your local repository to your github fork
     `git push`
Once your code is in your github fork, you can then submit a pull request for the team's review. You can do so with the following commands:

1. In GitHub click on the Pull Request button  
2. In the pull request select your fork as source and ForLAB as destination for the request
3. Write detailed message describing the changes in the pull request
4. Submit the pull request for consideration by the Core Team

If there are conflicts between your fork and the main project one, github will warn you that the pull request cannot be merged. If that's the case, you can do the following:

1. Add remote to your local repository using the following Git commands
     `git remote add upstream -f git@github.com: ForLAB`
2. Update your local repository with the changes from the remote repository by using the following Git commands (make sure you're in the branch you're submitting the code from)
     `git merge upstream/dev`
3. Resolve any conflicts locally and finally do another push with the command
     `git push`
Please keep in mind that not all requests will be approved. Requests are reviewed by the Core Team on a regular basis and will be updated with the status at each review. If your request is accepted you will receive information about the next steps and when the request will be integrated in the main branch. If your request is rejected you will receive information about the reasons why it was rejected
