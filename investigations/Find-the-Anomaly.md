# Find the Anomaly — Azure Monitor Threat Hunt

## The Ticket

I was assigned a simulated SOC ticket about a suspicious account in an Azure Log Analytics workspace, with almost no initial context. My objective was to investigate the logs, identify the suspicious account, and determine why the existing monitoring system failed to detect the activity.
## The Hunt

### Workspace Orientation

I began by exploring the Azure Log Analytics workspace to identify the available log tables. I located the custom sign-in logs and used Kusto Query Language (KQL) to investigate authentication activity and establish a baseline of failed sign-in attempts.

### Identifying the Anomaly

I filtered the authentication logs for failed sign-ins, grouped the results by user account, counted the failures, and sorted them in descending order.

One account stood out with 60 failed sign-in attempts, far more serious than the others. I narrowed my investigation to that account and examined its timestamps, source IP address, authentication results, and user agent.

I identified a successful sign-in associated with the same source IP address as the failed attempts. This pattern was consistent with a brute-force attack resulting in a potential account compromise.
