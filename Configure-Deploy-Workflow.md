The deploy workflow runs when you create a release on Github. You simply create the release, giving it a tag/version number, title, and description/changelog, and publish it.

By default, there is a [step](https://github.com/nickelc/upload-to-modio) at the end of the workflow that is commented out that can be uncommented and configured to automatically upload new release to [mod.io](https://skaterxl.mod.io/).

⚠️⚠️ **NOTE:** Because this action requires a mod ID, you will need to create the mod and upload your initial release manually.  Once you've uploaded your initial release, this step will then be able to automatically upload any subsequent versions.

## Generate mod.io Token
- Go to your user profile on mod.io.
- On the left hand side, select the API Access tab.
- Generate an OAuth 2 Management token with read+write access.

## Add Token as Secret
- Go to the repository's `Settings` -> `Secrets` -> `Actions`.  Click `New repository secret`.
![image](https://user-images.githubusercontent.com/1085747/161678990-8f83f46e-6c7c-4d62-8e09-fe27681b476c.png)
- Name your secret `MODIO_TOKEN` and use the token created earlier in the `Value` field.  Click `Add secret`.
![image](https://user-images.githubusercontent.com/1085747/162532461-4d2e0b46-74b4-4e5e-b895-6fcc60e1586e.png)

## Get Mod ID
Assuming you've already created your mod on mod.io, the way I've found it easiest to acquire mod IDs has been through the mod.io API.  If there's an easier way to acquire this ID, I'd love to hear about it!

Using the `https://api.mod.io/v1/games/629/mods?name-lk=modname` endpoint, replacing `modname` with the name of your mod,  you can effectively "search" for your mod by name.  The `629` is significant as it is SkaterXL's game ID on mod.io.  For documentation on how to call mod.io's API, [look here](https://docs.mod.io/#getting-started).

## Configure & Uncomment
Now that we've gotten created our MODIO_TOKEN secret and gotten our mod's ID, we can configure and uncomment out the last step in [deploy.yml](../blob/main/%7B%7Bcookiecutter.project_name%7D%7D/.github/workflows/deploy.yml#:~:text=%23%2D%20uses%3A%20nickelc/upload,release.body%20%7D%7D%7B%25%20endraw%20%25%7D)

- Find `mod: 0` and replace the `0` with the ID for your mod.
- To uncomment, simply remove the `#` in front of each line in the step.

![image](https://user-images.githubusercontent.com/1085747/162534329-8b3cc323-21f8-42f0-9255-69a840d63403.png)
