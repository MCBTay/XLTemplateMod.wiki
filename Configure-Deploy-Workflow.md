The deploy workflow runs when you create a release on Github. You simply create the release, giving it a tag/version number, title, and description/changelog, and publish it.

By default, there is a [step](https://github.com/nickelc/upload-to-modio) at the end of the workflow that is commented out that can be uncommented and configured to automatically upload new release to [mod.io](https://skaterxl.mod.io/).

⚠️⚠️ **NOTE:** Because this action requires a mod ID, you will need to create the mod and upload your initial release manually.  Once you've uploaded your initial release, this step will then be able to automatically upload any subsequent versions.

## Generate mod.io Token

## Add Token as Secret
- Go to the repository's `Settings` -> `Secrets` -> `Actions`.  Click `New repository secret`.
![image](https://user-images.githubusercontent.com/1085747/161678990-8f83f46e-6c7c-4d62-8e09-fe27681b476c.png)
- Name your secret `MODIO_TOKEN` and use the token created earlier in the `Value` field.  Click `Add secret`.
![image](https://user-images.githubusercontent.com/1085747/162532461-4d2e0b46-74b4-4e5e-b895-6fcc60e1586e.png)

## Get Mod ID

## Uncomment
