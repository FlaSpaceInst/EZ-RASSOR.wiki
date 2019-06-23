CONTRIBUTING NOTICE
----
This project is free and open-source under the `LICENSE license`_. Anyone can fork this repository and submit a pull request, however all pull requests are subject to review and approval by this project's `authors`_. All merged code becomes part of this project, and thus is subject to the same license as the rest of the code in this project. Any code in this repository may be deleted, modified, or rewritten at any time. **Ultimately the authors of this project, the Florida Space Institute, and NASA have final control over this project's code.** By submitting a pull request, you voluntarily surrender all the rights you possess over your code to the Florida Space Institute, NASA, and the authors of this project (with the good-faith expectation that your contributions will be adequately credited to you). New authors may be named periodically, depending on contribution size and project demands.

BRANCH HIERARCHY
----
To maintain a stable version of the code at all times, the following branch hierarchy has been adopted:

Feature Branch -> Dev -> Staging -> Master

**Feature branch:** _Everyone_\*

All new functions being added to the project will be done by creating a feature branch. Only work related to that specific feature should be done in that branch.

**Dev Branch**: _Collaborator_\*

The Dev branch will contain the code from a Feature branch that is ready to be added to the project. Any collaborator can merge to the Dev branch at any time.

**Staging Branch:** _Contributor_\*

When code in the Dev branch is ready to be reviewed, a pull request to go from Dev to the Staging branch can be made by any contributor. A complete unit test will be performed on the pull request. Pull requests will only be accepted if it passes all of the unit tests.

**Master Branch:** _BDFL_\*

Once the Staging Branch has enough changes to warrant a new release, a new PR from the Staging area will be created for the Master branch. Only the BDFL can accept a PR for this branch. The code in this PR will have been fully reviewed and approved of as an addition to the project. Every commit  to this branch means a new official version of the code.


Who Can Contribute:
----

This project is open-sourced, so anyone is allowed to contribute(And they're encouraged to!).  The project was started by the University of Central Florida (UCF), and new teams of students from the college will be assigned new features every year to add. These features are meant to be handled solely by the current UCF team as part of a senior design project. Additional features and issues meant for the public to take part in will constantly be added by the projects contributors*. These will be left unassigned so people know they are open to work on. If you are interested in working on a specific issue or feature please reach out in the issues discussion section. A contributor will respond to verify that it's alright for you to work on that issue. If you have an idea for a new feature branch, or find an issue you don't want to start yourself, Please feel free to contact us at ez.rassor@gmail.com.

**Everyone :**

The general public. This project is open to everyone interested in contributing. To maintain a working version for use by the Florida Space Institute and NASA, people are encouraged to reach out to the current contributors* to verify any feature branches and issues they would like to work on need help. Pull requests for already assigned issues, and feature branches earmarked for the UCF team will not be accepted. Pull requests for unassigned issues may be accepted on a case-by-case basis, but it is highly recommended that you reach out to the collaborators responsible for that section before starting any work you will eventually want added into the main project.

**Contributor :**

A contributor is anyone who has added code to the project. This group will have access to creating and editing feature branches not already assigned to the UCF senior design team. 

**Collaborator :**

The collaborators are made up of past UCF senior design teams, along with members of the Florida Space Institute and NASA to maintain the code. They are in charge of making sure the Dev branch is working before adding it to the Staging branch.

**BDFL :**

BDFL stands for Benevolent Dictator for Life. It is a single member, or small subset of team members that have the final say on major product decisions. They are the only ones that are able to accept a pull request into Master and officially release a new version of the project.

[Information on License Used](https://github.com/FlaSpaceInst/EZ-RASSOR/blob/master/docs/LICENSE.txt)

[List of original authors](https://github.com/FlaSpaceInst/NASA-E-RASSOR-Team/blob/master/docs/README.rst#authors)