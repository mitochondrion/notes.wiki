## Configuration
⏣SUPERIOR ULTRABEST™⏣ Git config. Provides fancy-pants aliases, sane default settings, and other useful miscellanea:  
https://github.com/mitochondrion/dotfiles/blob/master/.gitconfig  
https://github.com/mitochondrion/dotfiles/blob/master/.gitignore  

## Set up git hooks
Allow git hooks to be checked in with the repo
```bash
git config core.hooksPath .githooks
```

## Debug git command
```bash
GIT_TRACE=2 [GIT_COMMAND]
```

## Grep across all branches/commits 
```bash
git log -G[REGEX] --branches --all
```

## Find commits that add/remove specific text in a file
```bash
git log -c -S'missingtext' /path/to/file
```

## Bisect
```bash
git bisect start
git bisect good [working commit]
git bisect bad [broken commit]
git bisect [good|bad] # repeat until git finds the first bad commit
git bisect reset
```

## Rebase fork onto upstream
```bash
git remote add upstream git://github.com/[UPSTREAM_REPO].git
git fetch upstream -p
git rebase upstream [BRANCH]
```

## Resolve one-sided merge conflict
```bash
git checkout --ours [FILE]
git checkout --theirs [FILE]
```

## Show all stashes
```bash
git stash list | awk -F: '{ print "\n\n\n=========="; print $0; print "==========\n\n"; system("git stash show -p " $1); }'
```

## Cleanup
Clean local branches
```bash
git branch
git co develop
git branch --merged
git branch -d [MERGED BRANCH TO DELETE]
git branch --no-merged
git branch -D [UN-MERGED BRANCH TO DELETE]
```
* http://railsware.com/blog/2014/08/11/git-housekeeping-tutorial-clean-up-outdated-branches-in-local-and-remote-repositories/

Clean remote branches
```bash
git fetch -p (OR git remote prune origin)
git branch -r
git branch -r --merged
git push origin --delete [REMOTE BRANCH TO DELETE]
```

## List remote merged branches
Merged:
```bash
for branch in `git branch -r --merged | grep -v HEAD`; do echo -e `git show --format="%ci %cr %an" $branch | head -n 1` \\t$branch; done | sort -r
```
Un-merged:
```bash
for branch in `git branch -r --no-merged | grep -v HEAD`; do echo -e `git show --format="%ci %cr %an" $branch | head -n 1` \\t$branch; done | sort -r
```

## Remove a pushed /Pods folder
```bash
git filter-branch --index-filter 'git rm --cached --ignore-unmatch Pods/*' --tag-name-filter cat -- --all
git push --force
```

## Tags
Move tag:
```bash
git fetch -p --tags
git tag -d [tag]
git tag [tag]
git push --tags -f
```
Latest tag:
```bash
git describe --abbrev=0 --tags
```
Tag of current commit:
```bash
git tag -l --points-at HEAD
```

## Show all commits for a file
```bash
git log --follow BRANCH -- FILE
```