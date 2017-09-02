# Issues

Submitting issues can be done by anyone at any time. Don't be concerned about their relevancy or importance. What's truly important is that a feature or task that might need to be done is documented. If you think of something, add an issue in the issues tab. If it ends up not being important, it can easily be deleted.

# Spikes

A spike is basically a task that does not require coding. It usually involves research or design planning. These should be provided as an issue, with the label "question", and "[SPIKE]" at the beginning of the title. Anything learned or decided during the spike should be documented in the wiki, and a link to the wiki page should be provided in the issue description.

# Branches

When you are working on an issue, you should have a single branch for that issue. You should create the branch off of master, not off of a child branch. This ensures that when you begin an issue you are working with a stable version of the project.

There should be a branch naming convention, so that branches can easily be connected to issues.

# Project Boards

Project boards should have 5 columns:
* To Do - issues not currently in progress
* Blocked - issues that require the completion of a different issue before they can be completed
* In Progress - issues in progress
* In Review - issues that are completed, but not yet ready to be merged
* Merging - issues currently in a pull request
* Done - issues that have been merged

All issues should be assigned to a project. If it is not currently in progress, it should be in the To Do column of the project board.

When you have accepted an issue, you should move it to the In Progress column. A good rule of thumb is to not have more than one task in progress at a time, although this is not super important.

When you feel you have completed the issue to the best of your ability, you should move it to the In Review column. I'm not quite sure yet how reviewing of code will be done. It should be done to some degree, but I'm not sure what or how.

When the issue has been determined, by all active team members, to be completed and ready for merging, it should be moved to the Merging column.

And when the branch for the issue has been merged and deleted, it should be moved to the Done column.

# Rebasing

Rebasing is the process in git of taking the base of a branch and replacing it with another branch. Another way of putting it is that it's like taking the changes you've made in one branch and stacking them on top of the current version of another branch.

Rebases should be completed before reviews, and DEFINITELY before merging. This makes the merging of branches a whole lot easier, because all conflicts are handled before beginning the merging process.

Before the pull request, all commits on a branch should be squashed into one commit. The commit message should start with the issue number, as well as the title of the issue. That way, if you are looking at the commit history in master, you'll see a series of tasks rather than a series of small changes.

# Code Reviews

I'm still thinking about how code reviews should be done.

One option would be to look at the comparison of the branch with the master branch, but that might get hairy as it will change as changes are made during the review.

Another option would be to, once the task is completed, squash all commits for the task and comment on the diffs for that commit.

# Pull Requests

Once the review of the code has determined it to be of good enough quality to be introduced into master, a pull request should be created. The pull request should be linked to the issue that it fulfills. Before creating the pull request, be sure to rebase with master.