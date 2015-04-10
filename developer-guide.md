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
    git clone git@github.com:[USERNAME]/ forlab/ForLAB
4. When you clone the repository you should see, at least, 2 branches: dev and master. dev is the branch where the team does all the day to day development while master is the branch that is always up to date with the latest release.
This means, before starting any work, you should switch to the dev branch. You can do so with the following command:
    git checkout dev
