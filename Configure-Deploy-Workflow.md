The deploy workflow runs when you create a release on Github. You simply create the release, giving it a tag/version number, title, and description/changelog, and publish it.

By default, there is a [step](https://github.com/nickelc/upload-to-modio) at the end of the workflow that is commented out that can be uncommented and configured to automatically upload new release to [mod.io](https://skaterxl.mod.io/).

⚠️⚠️ **NOTE:** Because this action requires a mod ID, you will need to create the mod and upload your initial release manually.  Once you've uploaded your initial release, this step will then be able to automatically upload any subsequent versions.

## Generate mod.io Token

## Add Token as Secret

## Get Mod ID

## Uncomment
