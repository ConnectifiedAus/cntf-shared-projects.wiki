# Viewing Azure Container Apps Logs in the Portal

Use the Azure portal to inspect a Container App's live logs while reproducing an error, or query stored logs to investigate an issue over a longer period.

## View live logs

1. Sign in to the [Azure portal](https://portal.azure.com/).
2. Open **Container Apps** and select the affected container app.
3. In the app's left menu, under **Monitoring**, select **Log stream**.
4. Select **Console** to view output written by your application, or **System** to view messages from the Container Apps service.
5. For console logs, select the affected revision, replica, and container from the selectors if more than one is available.
6. Reproduce the error and watch the stream. Check the timestamp and container so you can match messages to the failing request or operation.

Console logs come from the container's standard output and standard error streams. If application logging is not configured to write there, the relevant messages won't appear in the console stream.

## Search stored logs

For logs from an earlier time, open **Logs** from the container app's menu (or **Monitor** > **Logs**) and run a query in the connected Log Analytics workspace. For example, replace `my-container-app` with the app's name:

```kusto
ContainerAppConsoleLogs_CL
| where ContainerAppName_s == "my-container-app"
| project Time=TimeGenerated, Revision=RevisionName_s, Container=ContainerName_s, Message=Log_s
| order by TimeGenerated desc
| take 100
```

To narrow the results to common error terms, add this line before `project`:

```kusto
| where Log_s contains "error" or Log_s contains "exception"
```

To inspect platform-generated messages instead, query `ContainerAppSystemLogs_CL` and filter on `ContainerAppName_s` in the same way. The available log tables depend on the environment's logging configuration; if the tables are missing, check that the Container Apps environment is connected to a Log Analytics workspace and that the portal's time range includes the incident.

## Use the logs to troubleshoot

- Start with the first error around the failure time; later messages may be consequences of the initial problem.
- Compare logs across revisions or replicas if the issue is intermittent or started after a deployment.
- Check system logs for startup, scaling, or container lifecycle problems, and console logs for application exceptions and diagnostic output.
- Note the revision, replica, container, and timestamp when sharing findings with the application owner.
