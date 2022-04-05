#### Because this template has workflow templates, you'll need to create a Personal Access Token with workflow permissions.  This will allow the <a href="../../actions">Setup Repository Action</a> to modify and create the CI/CD workflow files.

1. In Github, go to Settings -> Developer Settings -> Personal Access Tokens tab.
![image](https://user-images.githubusercontent.com/1085747/161677808-50c9d4c8-d882-4ab3-8980-5b921e849174.png)
1. Click `Generate new token`.
![image](https://user-images.githubusercontent.com/1085747/161677897-56c8992b-da98-41b7-b7e6-3249a35dd0fd.png)
1. Name the token whatever you'd like, and select the checkbox next to `workflow`.  This should also select all of the `repo` checkboxes above it.  Feel free to lower the expiration date of the token if desired.  Scroll to the bottom and click `Generate Token`.
1. **IMPORTANT:** It will only show you this token now, so copy it and paste it into a text file, or keep it open in another tab, or something of that nature to ensure you don't lose it.