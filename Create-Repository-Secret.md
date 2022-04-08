## Create Personal Access Token (PAT)
Using the personal access token with workflow permissions that was created in [Generate Workflow Access Token](https://github.com/MCBTay/XLTemplateMod/wiki/Generate-Workflow-Access-Token), we're going to create a repository secret in order for the Setup Repository Action to be able to modify/create our CI/CD workflow files.
- Go to the repository's `Settings` -> `Secrets` -> `Actions`.  Click `New repository secret`.
![image](https://user-images.githubusercontent.com/1085747/161678990-8f83f46e-6c7c-4d62-8e09-fe27681b476c.png)

## Add PAT as Repository Secret
- Name your secret `REPO_SETUP_TOKEN` and use the access token created earlier in the `Value` field.  Click `Add secret`.
![image](https://user-images.githubusercontent.com/1085747/161679269-ab1a9907-0521-4c35-93a5-bc848309e004.png)

