## When to execute

This outline steps through a process which should only be done during a release phase, and CAN only be done with someone with permissions to merge branches into main, which is going to be people primarily involved in release.

To be more specific, anyone with any role can make the PR, but it takes a release maintainer to actually push the merge button and accept it.  So the task of creating the PR can be delegated, but not the task of final submission.

## The Goal
The goal would be to create a merge PR, which, if submitted, makes the `main` branch identical to the current stabilization branch.  It can be verified as such by a third party.

## Making the PR itself

Anyone can do this step, no special permissions are required.

1.  You will need a fork of each repo in your own github account and the appropriate tokens / credentials to write to your own account.  You do not need write access to O3DE.  You can do all this using the GitHub website GUIs. 
2.  Ensure your remotes are set up correctly.  I will assume in all following that `upstream` is the real, actual o3de repo, and `origin` is your own private fork.

```
git remote -v
```

Example output:
```
origin  https://github.com/nick-l-o3de/o3de (fetch)
origin  https://github.com/nick-l-o3de/o3de (push)
upstream        https://github.com/o3de/o3de.git (fetch)
upstream        DO_NOT_PUSH (push)
```

if `upstream` is not the official repo (for example, `o3de/o3de.git`) you can use `git remote rename <OLDNAME> upstream` to rename it to `upstream`.
If `upstream` or `origin` is missing, you can use `git remote add <name> <url>` for example, `git remote add origin https://github.com/my-account/my-fork-name.git`
In addition, you can ensure that you will never push directly to upstream (if you have the ability to do so) by replacing the push URL for upstream with a nonsense URL that does not exist, like `git remote set-url --push upstream DO_NOT_PUSH`

3.  Get latest

``` 
git fetch upstream
git fetch origin
```

4.  Switch to a new branch from `main`.   Name it appropriately.
```
git switch -c merging_stabilization_2409_to_main main
```

5.  Merge stabilization into main tentatively.   Change the source branch (last parameter) as appropriate
``` 
git merge --no-ff -X theirs --no-commit upstream/stabilization/2409
```

If all went well, no messages will be output and the merge is ready.  But you should still check if there are any issues, so do the following steps.

6.  Fix merge issues.
Remember, the goal here is that the final merge should make `main` look literally exactly like stabilization, in git language this would mean that 
```
git diff --staged upstream/stabilization/2409
```
should output no diffs.
There isn't a lot of decisions to make here.  We want to discard anything that doesn't match stabilization.
So for each different possible merge conflict (if any show up), solve it exactly like this.
Start by issuing a `git status` and then follow these guidelines:
 a)  When the merge says the conflict is because it was 'modified by both', accept 'theirs' (the incoming change) and discard any of 'our' changes.  You can navigate to that branch in the github web site and look at the file if you get confused.
 b)  when the merge says the conflict is because it was 'deleted by them' (ie, it was deleted in stabilization) issue a `git rm <path>` to ack the delete.
 c)  when the merge says 'added by them', issue a `git add <path>` to ack the add

Once you're done here, there is the final step, to make it exact

7.  Fix accidental merges
```
git diff --staged upstream/stabilization/2409
```
Should show no changes.  You are done with this step when it does.
If it shows changes still, it means that Git merged something it should not have, and the code probably won't compile.
Fix it.
For each file that has a diff, we want it to be exactly like stabilization, so do this for each such file:
```
git checkout upstream/stabilization/2409 -- <full path to file that showed up in the diff>
```
You can continue to issue `git diff --staged upstream/stabilization/2409` periodically until no diffs show up
Having this show no output literally means that someone grabbing this PR or merging it would have no differences between stabilization, which is the goal here.

8. Upload the commit to your fork.
```
git push origin
```
This will open a clickable URL to merge it, but you can also manually create one on github.com/o3de/o3de

9. Open github, and create a PR to merge it into `main`.    Note that the default for github is not `main` so the first thing you should change is that you are merging into main.

10.  Open the PR, it is ready

## How someone else can verify it

1.  Open the created merge PR in github
2.  Note the incoming source user fork it comes from
3.  Go into your own git folder (it can be your own personal fork or your clone of the real one, just any clone of the repo)
4.  Make sure your remotes are set up correctly.  See step 2 of the previous section.  
The only difference here, is that you will need an additional remote - the remote of the user that uploaded the PR.
For example, my user is nick-l-o3de and the PR looks like this:
![image](https://github.com/user-attachments/assets/b83104ab-2ccb-46d5-bfb4-0bd52ab9a791)
You can click on the nick-l-o3de to see that it comes from https://github.com/nick-l-o3de/o3de.git (in the green `code` button).
This means to get access to it, I'd need to go to my o3de git folder and do this, which adds a new remote called `nick-l-o3de` and fetches the data from it, then switches to view that branch in the remote.

```
git remote add nick-l-o3de https://github.com/nick-l-o3de/o3de.git
git fetch nick-l-o3de
git switch -d nick-l-o3de/merge_stabilization_2409_to_main
```

now I can do a 
```
git diff upstream/stabilization/2409
```

to ensure that there is no difference between this proposed PR and stabilization/2409
```

## Release day
On release day, someone with access to the repos, will need to accept the PR, by merging it by clicking the merge button.
Note that building the PR or running it thru DCO/AR is not relevant to this process, as the stabilization branch already only contains known-good code that is already covered by AR and DCO.


