In order for this template repository to be effective, it leverages a library called [cookiecutter](https://github.com/cookiecutter/cookiecutter).  This library handles all of the renaming and moving of files into their final destination.  There are few values to configure here, described below.  Once this file is updated and the changes are committed, the Setup Repository action will run.

- **project_name** - This is the project name, recommended to be set the same as your repository name.  This is the most heavily used field by cookiecutter, without question.  I'd avoid spaces and special characters, as this will ultimately be the "name" of your mod and DLL.
- **author** - Used for setting up `Info.json`.  I generally use my GitHub username.
- **sxl_path** - This is used the in the post-build step for the project.  This is how Visual Studio knows where to copy the files out to when you build in debug mode.
- **version** - This is used in both `repository.json` and `Info.json`.  It's arguably the least useful of the bunch, as that value will be overwritten upon the first Release you create.

![image](https://user-images.githubusercontent.com/1085747/161680948-e6397ec6-03e4-40a4-9949-5b5cce8d3c20.png)