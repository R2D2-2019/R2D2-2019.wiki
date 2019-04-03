## Git philosophy
## Master branch
This branch will contain the most recent release of the release branch. The aim is to push a working version of the release branch at the end of every sprint. The master branch is to be only controlled by the leads so that the quality of the release can be guaranteed to a customer and guaranteed to work.
## Release branch
Whenever a new feature is ready, it can be merged in the release branch by the reviewer provided that they have permission of a lead. The release branch contains only working code which is a bleeding edge version waiting to be reviewed. **No working in the release branch!** For small bugs a patch-branch/hotfix-branch can be made.
## Feature branches
Every feature has its own branch. This branch will be created from the most current release branch. All feature branches follow the same naming guidelines in the form of &quot;feature-(name of feature)&quot;. The contents of feature branches are usually not reviewed. So it's okay to stash your work and or test code on a feature branch.
## Hotfix- and patch-branches
A patch-branch is made when there is a bug in the release branch it is used to fix said bug. The same goes for the hotfix branch but for the master branch. These branches are made under supervision of the leads of a lead and/or a scrummaster. Patch or hotfix branches are similarly named as feature branches &quot;hotfix-(description)&quot; or &quot;patch-(description)&quot; .<br><br>
**Note:** all spaces are replaced with underscores(_) just like file names for example 'feature-Noise_reduction'.
## Merging
When a feature is ready it is essential that the release branch is merged into the feature branch to avoid merge conflicts in the release branch. After the merging is completed a pull request is made and is pulled when reviewed.

## Pull request

When a feature is finished and checked and no further merges are needed a pull request can be made on the GitHub website. Be sure that no other merges have been made before you create a pull request. A pull request contains a small description of the work that has been added.

# Git workflow cheat-sheet

This is a small cheat-sheet containing simple example commands to ensure workability of the git workflow.

## Starting a new feature

This should be quite simple, `git branch feature-{feature-name}` creates a branch. Then with the  command `git checkout {branch-name}`  moves you to this branch. Or `git checkout -b {branch-name}`

## Committing

To add new files `git add path/to/file.cpp`.

**Don&#39;t** use git add \* or git add -a. This could add unwanted files to the repository, for this reason **the use of git gui and github desktop is also prohibited**. If you do want a client use git tortoise.

To create a commit: `git commit` and type a message (quit with `:wq` ) or `git commit -m "Commit Message"`.

## Force push

The usage of the force push command is banned. Under certain circumstances this command can be used only if consulted with a lead.

Resolving merge conflicts

Pulling the release branch into your feature branch: git merge --no-ff release . This will list all the conflicts, so resolving conflicts will be easier. It is also recommended to use clion to resolve conflicts.

## Before submitting a pull-request

before you submit a pull-request check these conditions:

- Is my feature release-ready?
- Does my feature work according to the list of requirements?
- Have I merged with the most recent development version?
- Have I resolved all merge conflicts?

After this create a pull-request on the GitHub website, the website defaults to the master branch so please make sure the pull-request is from a feature branch to the release branch. Also communicate to your team and everyone else working on this module you issued a pull-request so they don&#39;t create a conflicting pull-request.

## Step-by-step guide

All people working on features for their modules must adhere to the git workflow to ensure the steady development of r2d2. So we created a step-by-step guide to help.

Start working on a new module:

1.  `git clone {repository address}`
2.  `git checkout release`
3.  `git pull`

## Create a new feature branch:

1. ` git checkout release`
2.  `git pull`
3.  `git branch {feature-name}`
4.  `git checkout {feature-name}`

## Committing

1. `git add path/to/file.cpp`
2. `git commit -m "Commit message"` or `git commit`
3. `git push`

## Merging

1. `git merge --no-ff release`

## Pull-request

If all steps above are carried out with precision and correctly and the feature is complete and holds the set code quality standards it is time to create a pull request. Another engineer should then review the pull request before merging the feature into release.
