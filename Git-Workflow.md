## Basics

We work from the `staging` branch, which is merged into `master` in advance of each demo.

## Starting a new ticket

```sh
# Start from staging when creating a new branch
git checkout staging

# Make sure staging is up to date
git pull

# Create a new branch for your ticket, like feature/182/standardize-css
git checkout -b feature/<ticket#>/<2-3-word-description>
```

## At the beginning of each day

Pull in the latest changes from staging. There are two ways to do this:

1. `git pull origin staging` from your branch. This will `git fetch` the latest changes from staging, then attempt to `git merge` them into your branch.

2. Rebase:
```sh
# commit or stash any changes first

git checkout staging

# Pull in the latest changes
git pull

git checkout <your branch>

git rebase staging
```

This will rewind your branch to the point where it diverged from staging, add the staging updates to your branch, then replay your changes on top of them. The next time you push your branch to Github, you may have to `git push -f`.

## At the end of each day

Commit your changes and push them to Github.

## When you're done

You'll need to open a pull request. Make sure your code works by testing it locally (on https://localhost:5000). Then make sure all of your changes are committed and pushed up to Github.

On Github, find your branch at https://github.com/the-difference-engine/rescue-leftover-cuisine2/branches and press New pull request. If this code completely finishes the ticket work, you can add a line at the top of the file that says `Closes #<your issue number>`, like `Closes #182`. Then fill out the rest of the format.

Then create the pull request and ask another team mate for a code review.

Once one or multiple peers have provided a code review, Henry or Bryan will also provide a code review.

At this point, there may be changes you need to make. You can make these changes on your local branch, commit them, and `git push` them as normal, and they'll show up on the existing PR.

Once all of the changes have been made and the PR is ready to merge, Henry or Bryan will approve the PR. At this point, you can merge at your leisure.