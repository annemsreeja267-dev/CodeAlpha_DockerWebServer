# CodeAlpha Project 4: Docker Web Server with Azure CI/CD

A static Nginx website packaged as a Docker image. This project demonstrates local container development and an Azure Pipelines workflow that builds and checks the image, publishes it to Azure Container Registry (ACR), and deploys it to Azure App Service.

## Overview

The site serves a project-specific Nginx status page with the heading **CodeAlpha Docker Web Server is running**. The Dockerfile copies it into the Nginx Alpine image, which listens on port 80 inside the container.

The repository supports two CI paths:
- GitHub Actions builds and checks the container.
- Azure Pipelines builds and smoke-tests every pull request. On changes to main, it also pushes an image to ACR, deploys it to App Service, and checks the live page.

## Architecture

~~~text
Developer push or pull request
          |
          v
Azure Pipelines: build Docker image
          |
          v
Run container and check HTTP response
          |
          +---- Pull request: stop after validation
          |
          +---- main: push build-ID tag to ACR
                         |
                         v
                  Azure App Service
                         |
                         v
                  Live HTTP smoke check
~~~

App Service pulls the private ACR image using its system-assigned managed identity. Pipeline connections provide separate permissions to push the image and deploy the web app.

## Project structure

~~~text
.
├── .github/workflows/docker.yml  # GitHub Actions build and response check
├── azure-pipelines.yml           # Azure build, ACR push, App Service deploy
├── Dockerfile                    # Nginx image and static page copy
├── index.html                    # Website content
└── README.md                     # Setup and project documentation
~~~

## Technical stack

- Docker
- Nginx Alpine
- HTML
- Azure Pipelines
- Azure Container Registry
- Azure App Service for Linux custom containers
- GitHub Actions

## Local setup and execution

Install Docker Desktop or Docker Engine, start it, then run these commands from the repository folder:

~~~powershell
docker rm -f my-website
docker build --no-cache -t my-webserver .
docker run -d --name my-website -p 8080:80 my-webserver
~~~

Open [http://localhost:8080](http://localhost:8080). You should see **CodeAlpha Docker Web Server is running**. The remove command clears the old named container so port 8080 serves the rebuilt image.

Useful container commands:

~~~powershell
docker ps
docker logs my-website
docker stop my-website
docker start my-website
docker rm my-website
~~~

If port 8080 is already in use, change the host port, for example use -p 8081:80 and open http://localhost:8081.

## Azure setup

Azure resources and Azure DevOps connections must be created in your own account. The pipeline YAML contains placeholders; replace each with the names for your environment before running it. Keep credentials in Azure DevOps service connections, never in the repository.

### 1. Create Azure resources

In the Azure portal, create:
- An Azure Container Registry (ACR).
- A Linux App Service web app configured for a custom container.
- An App Service plan that supports Linux containers.

The Nginx container listens on port 80, which is the default HTTP container port expected by App Service. Check the plan and registry pricing in your subscription before creating resources.

### 2. Let App Service pull from ACR

Use the App Service system-assigned managed identity for image pulls. In Azure Cloud Shell (Bash), set these values to your resource names:

~~~bash
RESOURCE_GROUP="your-resource-group"
APP_NAME="your-linux-web-app"
ACR_NAME="your-registry-name"

az acr config authentication-as-arm update --registry "$ACR_NAME" --status enabled

PRINCIPAL_ID=$(az webapp identity assign \
  --resource-group "$RESOURCE_GROUP" \
  --name "$APP_NAME" \
  --query principalId --output tsv)

ACR_ID=$(az acr show \
  --resource-group "$RESOURCE_GROUP" \
  --name "$ACR_NAME" \
  --query id --output tsv)

az role assignment create \
  --assignee "$PRINCIPAL_ID" \
  --scope "$ACR_ID" \
  --role AcrPull

az webapp config set \
  --resource-group "$RESOURCE_GROUP" \
  --name "$APP_NAME" \
  --generic-configurations '{"acrUseManagedIdentityCreds": true}'
~~~

This gives the web app pull permission only. The Azure Pipelines ACR connection needs push permission.

### 3. Create Azure DevOps service connections

In Azure DevOps, open **Project settings → Service connections** and create:

- An **Azure Resource Manager** connection named to match azureServiceConnection in azure-pipelines.yml. Prefer workload identity federation. Grant the connection access to the subscription or resource group containing the web app.
- A **Docker Registry** connection for ACR named to match acrServiceConnection in azure-pipelines.yml. Give it ACR push permission, such as the AcrPush role.

Authorize these connections for the pipeline when Azure DevOps prompts you.

### 4. Set pipeline values

In azure-pipelines.yml, replace the placeholder values:

- acrLoginServer: the ACR login server, such as your-registry.azurecr.io.
- acrServiceConnection: the exact Azure DevOps Docker Registry service connection name.
- azureServiceConnection: the exact Azure Resource Manager service connection name.
- webAppName: the exact App Service web app name.

The image repository is codealpha-docker-webserver. Image tags use the Azure Pipelines build ID so each deployment can be traced to a run.

### 5. Create and run the pipeline

In Azure DevOps:
1. Create or open a project and connect the GitHub repository annemsreeja267-dev/CodeAlpha_DockerWebServer.
2. Select **Pipelines → New pipeline**, choose GitHub, and authorize repository access.
3. Select **Existing Azure Pipelines YAML file** and choose /azure-pipelines.yml.
4. Review the service connection authorization, save, and run.

Pull requests to main build and smoke-test the container without pushing or deploying. Successful runs on main push the image to ACR, deploy it to App Service, and wait for the live page to return the expected text.

## Query endpoint

This is a static website, not an API. It responds to GET / and GET /index.html. The local URL is http://localhost:8080/; the deployed URL is https://<web-app-name>.azurewebsites.net/.

## Retrieval workflow

There is no application-level data retrieval. A browser requests the root page, Docker forwards the request to Nginx on port 80, and Nginx returns index.html.

## Testing and monitoring

The Azure pipeline runs these checks:
1. Builds the Docker image.
2. Starts the container and retries an HTTP request until the expected page text is returned.
3. Pushes to ACR only after a successful check on main.
4. Deploys the same build-ID-tagged image to App Service.
5. Retries a live HTTP request and fails the run if the expected page does not appear.

To monitor execution, open **Azure DevOps → Pipelines → Runs** and inspect the stage and task logs. For a successful build, check **ACR → Repositories → codealpha-docker-webserver** for the build-ID tag. In Azure portal, use the App Service **Log stream** and **Metrics** views to investigate startup or availability problems.

GitHub Actions remains available as a separate container build and response check under the repository's **Actions** tab.

## Limitations

- The app serves one static page and has no backend, database, or dynamic content.
- Azure resources and service connections are not created by this repository; they must be configured in your Azure and Azure DevOps accounts.
- The pipeline deploys automatically from main. Add protected branches and an approval or staging slot before using a similar workflow for production.
- Azure resources may incur charges depending on the selected registry and App Service plan.

## Future enhancements

- Deploy first to an App Service staging slot, run the smoke check there, then swap to production.
- Add Application Insights for request and availability telemetry.
- Add a cleanup policy for old ACR image tags.
- Add image vulnerability scanning before deployment.

## References

- [Azure Pipelines: deploy a container to App Service](https://learn.microsoft.com/en-us/azure/devops/pipelines/apps/cd/deploy-docker-webapp?view=azure-devops)
- [Configure App Service to pull from ACR with managed identity](https://learn.microsoft.com/en-us/azure/app-service/configure-custom-container?pivots=container-linux&tabs=debian)
- [Azure App Service plans and limits](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits)

## Summary

This project combines Docker, ACR, Azure Pipelines, and Azure App Service. Pull requests validate the container; changes to main publish a traceable image, deploy it, and verify the live site response.
