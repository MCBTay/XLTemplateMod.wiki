Welcome to the XLTemplateMod wiki!

## Getting Started
1. Create new repository leveraging this template.  Once created, use the following steps to complete setup.
1. [Generate workflow access token.](https://github.com/MCBTay/XLTemplateMod/wiki/Generate-Workflow-Access-Token)
1. [Create repository secret.](https://github.com/MCBTay/XLTemplateMod/wiki/Create-Repository-Secret)
1. [Modify cookiecutter.json.](../../edit/main/cookiecutter.json) [(Read More)](https://github.com/MCBTay/XLTemplateMod/wiki/Modifying-cookiecutter.json)
1. [Wait for action to complete.]()
1. Clone your repository down to your local system, and happy modding!

## What Is This Project?
This is a boilerplate mod project for SkaterXL that allows you to quickly get a buildable, installable mod running within minutes with CI/CD capabilities in Github.

A brief overview of some of the files:
  - `.github/workflows/msbuild.yml` [view](../blob/main/{{cookiecutter.project_name}}/.github/workflows/msbuild.yml) - A Github Actions workflow that will automatically build your project on any commit to `main` or merged pull request into `main`. 
  - `.github/workflows/deploy.yml` [view](../blob/main/{{cookiecutter.project_name}}/.github/workflows/deploy.yml) - A Github Actions workflow that will automatically build, compress, and deploy your version to mod.io with changelogs.
  - `ProjectName\References` [view](../tree/main/%7B%7Bcookiecutter.project_name%7D%7D/%7B%7Bcookiecutter.project_name%7D%7D/References) - A folder to contain various DLL references you might need from SkaterXL.  A few are added for you by default, but feel free to add others as needed.  Generally you wouldn't want to version your assemblies, but these are particularly helpful when it comes to the CI/CD pipelines.
  - `ProjectName\Info.json` [view](../blob/main/%7B%7Bcookiecutter.project_name%7D%7D/%7B%7Bcookiecutter.project_name%7D%7D/Info.json) - A critical file for Unity Mod Manager compatible mods.  This file is heavily modified by the cookiecutter templating, but in general contains the mod ID, mod name, version, as well as specifying the DLL to load and the method to invoke in it.
  - `ProjectName\Main.cs` [view](../blob/main/%7B%7Bcookiecutter.project_name%7D%7D/%7B%7Bcookiecutter.project_name%7D%7D/Main.cs) - Generally your starting point our how the mod will initially get invoked (configured via `Info.json`).  
  - `ProjectName\Settings.cs` [view](../blob/main/%7B%7Bcookiecutter.project_name%7D%7D/%7B%7Bcookiecutter.project_name%7D%7D/Settings.cs) - Basic implementation of Unity Mod Manager settings -- you could use this to save/load mod settings that display in the Unity Mod Manager pop up.
  - `.gitignore` [view](../blob/main/%7B%7Bcookiecutter.project_name%7D%7D/.gitignore) - Standard Github VisualStudio .gitignore.  Keeps you from unintentionally versioning files that are generated at compile time, for example.
  - `README.md` [view](../blob/main/%7B%7Bcookiecutter.project_name%7D%7D/README.md) - basic readme, by default only has the project name in it.
  - `repository.json` [view](../blob/main/%7B%7Bcookiecutter.project_name%7D%7D/repository.json) - this is used by Unity Mod Manager.  Keeping this file up to date (the workflows will do it for you 😉) allows you to update the mod within Unity Mod Manager.

## What Are Workflows and How Will They Help Me?
[Read Github Actions Documentation here.](https://docs.github.com/en/actions/learn-github-actions)

Simply put, workflows are a way to automate repetitive tasks that are a part of your development process.  They also provide a way to ensure that your code is buildable on a system other than your own, which is always a good idea.  There are two workflow files in this template project, with more details explained below:
- `msbuild.yml` - This is a continuous integration workflow.  Commits to `main` and pull requests into `main` will trigger this action.
  - Installs some dependencies and tools.
  - **Optional:** Commented out in the file are steps to use [SonarCloud](https://sonarcloud.io/) for static code analysis.  It's fine to leave this commented out if you never plan to use it.
  - Builds your solution in `Release` configuration.
  - Creates a zip file that is your installable mod and uploads it as an artifact to the build.
- `deploy.yml` - This runs when you create a release on Github.  You simply create the release, giving it a tag/version number, title, and description/changelog, and publish it.  This action will get triggered and perform:
  - Installs some dependencies and tools
  - Updates and commits your `Info.json` file with the new version number you entered.
  - Builds your solution in `Release` configuration.
  - Runs any unit tests, if there are any.
  - Creates a zip file that is your installable mod and uploads it as an artifact to the release.
  - Updates `repository.json` file with your new release.
  - **Optional:** Commented out in the file is a task that can upload the zip that was just built straight to [mod.io](https://skaterxl.mod.io/).  This requires you have the mod ID, so this doesn't have the capability to _create_ mods on mod.io.  You would need to create the mod and upload the initial release.  After that, if you'd simply need to create a token on mod.io that the workflow can use, and find your mod id.
