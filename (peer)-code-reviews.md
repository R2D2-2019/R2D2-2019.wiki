
# Peer review process

## Merge with the release branch

So you have finished your feature in your branch and want to merge into the release. To accomplish this please submit a pull-request on github. To have your pull request accepted it has to pass multiple checks.

  

1.  First it needs to be reviewed by a team member, this can be done by simply pressing a button but it is recommended to be critical of the code. If the code is not sufficiently reviewed you and your reviewers will eventually be exposed.
    
2.  Second it needs to pass all travis checks which always include build checks, if it doesn’t build it doesn’t merge.
    
3.  Thirdly it cannot have any merge conflicts, to avoid this it is recommended to pull the release branch to your feature branch and resolve merge conflicts there.
    
4.  After passing all these checks a feature branch can be merged into release.
    

## Merge with the master branch

When the release branch is ready to merge with the master branch you can create a pull-request in a similar way when merging with the release branch. It's similar for the tests, these need to be successful and the merge conflicts need to be resolved. The review process is a little different this time.

The pull request needs to be reviewed by someone appointed by the leads and one of the leads themselves. The tests will also be reviewed to ensure the code is of sufficient quality.

The goal is to merge the release into master at the end of a sprint this way we review only once a week.

### Feedback points during a PR review
When reviewing your PR to master, the reviewer will create a so-called conversation. A review consists of multiple conversations. A conversation is linked to a certain line of code.
The person that opens the conversation, is also the one who resolves it. You *don't* resolve conversations yourself.

## Review guide:

below we will specify a few points that might be useful checking each others code.

  

-   Naming of variables(are they useful, not too long, does it describe the variable)
    
-   Code duplication
    
-   Code style(in line with the [[style guide]])
    
-   Do you understand what is coded
    
-   General code quality

> Written with [StackEdit](https://stackedit.io/).