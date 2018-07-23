## Create major release

If you want to create a major release which increases the version number by 1 (ex. from v1.x to v2.x), then you need to include **[BREAKING CHANGE](https://conventionalcommits.org/#summary)** in the description of your squash commit.

**Screenshot:**

![image](https://user-images.githubusercontent.com/469989/43083963-f8804c02-8e97-11e8-894b-5f967ba8d9a8.png)

**Note:** If you want to do a major update on multiple projects (with one PR), then you need to list them separated by commas:

> refactor(api-client,core): Change import structure (#1234)