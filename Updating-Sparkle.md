This repository exists as a workspace to update the patches that maintain our
changes to the Sparkle source. The branch structure is:

1. master - Exactly a clone of upstream's master branch
2. crystalnix - An archive of the changes to Sparkle made by Crystalnix
3. Release branches - Branched from upstream release hashes, with Viasat patches played on top

When updating Viasat Browser to a new Sparkle release, first update the IHS/Sparkle
master branch with the latest from upstream.

```bash
# Add the upstream branch as a source (only needs to be done once)
git remote add sparkle https://github.com/sparkle-project/Sparkle.git

# Fetch upstream master and merge
git fetch sparkle master
git merge sparkle/master

# Push to IHS/Sparkle
git push origin master
```

Then checkout the commit hash corresponding to the new Sparkle release, e.g.:

```bash
git checkout 1ff1577108686f267092708bb41df0627ae42c68
```

Create a new branch titled with the new release version, e.g.:

```bash
git checkout -b 1.21.3
```

Apply the existing patches one at a time, in order. Fix any merge errors as they
arise, then commit the changes. After applying the patch, create a new patch and
update the patch stored in sparrowtrunk (do this even if the patch applied
without conflicts; it will at least update the indices in the patch).

```bash
# The flags used below increase the likelyhood that the patch will apply
git apply -C1 --3way --ignore-space-change --ignore-whitespace /path/to/sparrowtrunk/third_party/sparkle/patches/000_build_configuration.patch

# Resolve conflicts and stage changes
git add --all

# Create a new patch (even if no conflicts occurred)
git diff --staged > /path/to/sparrowtrunk/third_party/sparkle/patches/000_build_configuration.patch

# Commit the patch, using same commit message as previous version
git commit -m "Patch 0: Build configuration"

# Push branch to IHS/Sparkle once all patches are merged
git push origin 1.21.3
```

Also be sure to update DEPS in sparrowtrunk to point at the new release hash (in
this example, 1ff1577108686f267092708bb41df0627ae42c68). Note that DEPS contains
not only Sparkle, but the submodules it depends on (which gclient sync does not
support). Update the dependency hashes if needed, too.

If new changes are required in the new release branch or on an existing release,
make the changes on that Sparkle release branch. Before git add / commit, create
a new patch to be added to sparrowtrunk.

```bash
git diff > /path/to/sparrowtrunk/third_party/sparkle/patches/00X_new_feature.patch

# Commit the patch
git add --all
git commit -m "Patch X: New feature"
```