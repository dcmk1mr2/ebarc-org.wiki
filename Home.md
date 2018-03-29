# Welcome to the ebarc-org wiki!

## Repo Recommended Practices

### Working With Issues

It can become daunting when one creates a branch to fix every new issue and feature, but it need not be. This method provides a starting point. (There are many—and likely better ways—to do this.)

1. At Github create a new issue—giving it a succinct but meaningful name—and note its number. You will forever be able to link directly to it by writing an octothorp and that number (e.g., #38) in comments.
2. Locally, use `git pull` to make sure your local `master` branch is fully in sync with `origin`.
3. Locally, create a new local branch to take care of the new issue. For example, `git checkout -b i38-something`, where `i38-` references _Issue #38_ and `something` is a short tag to remind __you__ what that issue is about, for example, for when you list a bunch of local branches. It's of very little help when you do that and see a listing like:

```
Martin1
Martin2
Martin-new
```

#### What to do after that?

In short, 

1. Solve the issue locally 
2. Create a pull request (PR) 
3. Merge it with `master` 
4. Delete the local and remote issue branches 
5. Delete the local "remote tracking branch" reference, if applicable 
6. Close the issue, if applicable

There are ways of doing much—if not all of this—from the CLI, but a hybrid—and perhaps more didactic—method combining the Github UI and the local CLI is detailed, below.

1. Work on your local issue branch incrementally, testing as you go **and trying to remain focused on the issue** at hand. If you find other bugs—or think of new features as you work—make note of them so you can create new issues or feature branches to _take care of them **later**_.
2. When done, push your issue branch to the repo with `git push -u origin <branch_name>`.
3. At Github, open a PR referencing the issue # in its comment, _and whether this PR will close the issue or not_.
4. If the PR appears mergeable according to the Github UI, accept the PR noting in the merge comment if it closes the issue it addresses. This merges it with `master`.
5. Delete Github's issue branch using the button proffered by the Github UI after a successful merge.
6. Locally, switch to the `master` branch with `git checkout master` and pull the merged changes from Github's version of `master` using `git pull`.
7. Delete the local issue branch with `git branch -d <branch_name>` as it's served its purpose.
8. Lastly, delete the remote tracking branch from the local repo's index with `git fetch origin -p`. _Note that this removes all obsolete local remote-tracking branches for any remote branches that no longer exist on the remote._
9. At Github, close the issue, if applicable. Some issues are ongoing and remain open. For example, the current one pointing out markup errors.
10. Pat yourself on the back.

