# Motivation

Now that `MadNkLO` has significantly diverged from the main `Madgraph5_aMC@NLO` branch we keep a separate development trunk in git from our parent program, which is in bazaar. It is however important that we maintain the possibility to cleanly merge back and forth development in either branches.

# Crocodile mouth merging scheme

## Structure

The proposed approach is to follow the following diagram:

![building a tooth in the crocodile scheme](https://user-images.githubusercontent.com/12328649/53497119-c888ce80-3aa3-11e9-9b0d-2ea68a7e26a8.png)

The main features are the following:
* in each development tree, we maintain an `interface` branch
* if a development in the `master` branch of one tree warrants to be imported into the other tree, the master is merged into the interface within its tree
* to port the changes to the target tree, a short-lived branch is checked out from its interface branch and one commits the exact content of the source interface branch. One then merges the short-lived branch into the interface using the target versionning system.

## Commands

\<Insert code to monkey-copy\>

