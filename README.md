# Implementing an Azure Function with an HTTP Trigger

## Objective

Create a Function App with an HTTP trigger function, configure Application Insights and Log Analytics monitoring, and validate the function execution.

## Resources Created

- Function App `functionapp13` in East US
- HTTP trigger function `HttpTrigger1`
- App Service plan `ASP-30922974880e45b27` in East US
- Storage account `30922974880e45b295ca` in East US
- Application Insights `functionapp13` in East US
- Log Analytics workspace `logworkspace` in East US

## Implementation

### 1. Create the Function App

Created the Function App `functionapp13` to host the serverless workload.

![Function App](images/01-function-app.png)

### 2. Create the HTTP trigger

Created the HTTP-triggered function `HttpTrigger1` and confirmed it was enabled.

![HTTP trigger](images/02-http-trigger.png)

### 3. Configure monitoring

Provisioned the Log Analytics workspace `logworkspace` for telemetry and diagnostics from the Function App environment.

![Log Analytics workspace](images/03-log-analytics-workspace.png)

### 4. Review the deployed resources

Reviewed the resource group to confirm the Function App, App Service plan, storage account, Application Insights, and Log Analytics workspace.

![Resource group resources](images/04-resource-group-resources.png)

## Validation

Opened the Function App URL to confirm the app was running, then executed `HttpTrigger1` with Test/Run. The function returned HTTP 200 OK with the response `Hello, Azure. This HTTP triggered function executed successfully.`

![Verify Function App](images/05-verify-function-app.png)

![Test run function](images/06-test-run-function.png)

## Key Learnings

- Creating a Function App and HTTP trigger function in the Azure Portal
- Application Insights and Log Analytics monitoring for Functions
- Validating function execution with Test/Run and HTTP status codes
