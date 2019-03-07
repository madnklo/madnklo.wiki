# Motivation

Now that `MadNkLO` has significantly diverged from the main `Madgraph5_aMC@NLO` branch we keep a separate development trunk in git from our parent program, which is in bazaar. It is however important that we maintain the possibility to cleanly merge back and forth development in either branches.

# Crocodile mouth merging scheme

## Structure

The proposed approach is to follow the following diagram:

![building a tooth in the crocodile scheme](https://user-images.githubusercontent.com/12328649/53501176-0689f080-3aac-11e9-8ed4-9910e0795d7d.png)

The main features are the following:
* in each development tree, we maintain an `interface` branch
* if a development in the `master` branch of one tree warrants to be imported into the other tree, the master is merged into the interface within its tree
* to port the changes to the target tree, a short-lived branch is checked out from its interface branch and one commits the exact content of the source interface branch. One then merges the short-lived branch into the interface using the target versionning system.

One we start building a few steps back and forth, the name of the process should become obvious:

![the crocodile mouth](https://user-images.githubusercontent.com/12328649/53502308-16a2cf80-3aae-11e9-8135-6c0067a7f1b1.png)

## Commands

**IMPORTANT: to keep the detailed history of the importation, make sure that all merges use the `--no-ff` option, see [this link](https://mijingo.com/blog/why-you-shouldnt-use-git-fast-forward) for a discussion of why.**

### How to synchronize from Bazaar to Git

*Note: using the interface branch in the source repo so we directly import from the `master`*

We assume that we are in a directory where the bzr source repo (master) and the git repo are two direct subdirectory: 
```
$> ls .
./MadNkLO-bzr
./MadNkLO-git
```

1. In the bzr source, make sure that you are up-to-date
```
cd MadNkLO-bzr
bzr pull
cd ..
```

2. In the git repo, go to the interface branch, synchronize with master and create the short-lived 'tooth' branch
```
cd MadNkLO-git
git checkout interface
git merge master -no-ff # We use 'no fast-forward' to visibly separate the master and interface branches
git checkout -b tooth-bzr_revno_XXX # put the bzr revno you want to merge instead of XXX
```

3. Overwrite the git content with the bazaar source
```
cp -r ../MadNkLO-bzr/* .
git add * 
git commit -m "imported changes from bazaar commit revno XXX"
git checkout interface
```

4. Merge the tooth to the interface, then the interface to the master
```
git pull # the next merge will create a commit so make sure to synchronize first with the remote!
git merge tooth-bzr_revno_XXX --no-ff 
[resolve conflicts if necessary]
git checkout master
git pull
git merge interface --no-ff
[resolve conflicts if necessary]
```

