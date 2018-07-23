This project defines a **System API** to be run on the MuleSoft Anypoint CloudHub environment. The code doesn't require CloudHub deployment, but the POM is set up to deploy there.

## Jenkins Requirements

This project includes a `Jenkinsfile` that requires the following credentials to be set up in Jenkins:

|Credential|Type|Description|
|---|---|---|
|${ENV}.cloudhub.credentials|Username/Password|Credentials for logging into CloudHub, for the deployment. `ENV` Must be defined in Jenkins, too.|