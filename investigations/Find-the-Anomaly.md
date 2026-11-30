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
## The Gap

### Disabled Diagnostic Logging

I investigated the AzureActivity logs using KQL and discovered that a storage account's diagnostic setting had been deleted.

This is consistent with a defense-evasion technique known as Defense Impairment (MITRE ATT&CK T1685).

Without diagnostic logging, the security team loses visibility into storage read, write, and delete operations, making it difficult to investigate potential data theft, unauthorized access, and data tampering.

### Misconfigured Alert Threshold

I reviewed the existing failed sign-in alert rule and discovered that its threshold was configured to trigger at 500 or more failed authentication attempts per user.

The suspicious account generated only 60 failed attempts, meaning the activity never reached the configured threshold.

Although the authentication logs were available, the alert was configured too high to detect the suspicious activity, creating a gap in automated detection.
## What I Would Do

- **Restore Diagnostic Logging:** Re-enable diagnostic logging on the storage account to restore visibility into storage operations. However, this will not recover logs that were never collected.
- **Enforce Azure Policy:** Configure Azure Policy to automatically deploy required diagnostic settings and identify non-compliant storage accounts.
- **Monitor Diagnostic Setting Deletions:** Create an Azure Activity Log alert to notify the security team whenever diagnostic settings are deleted.
- **Improve Sign-In Detection:** Adjust the failed sign-in alert threshold based on normal authentication activity, narrow its detection scope, and maintain an Azure Workbook to visualize anomalies that automated alerts may miss.
## The Sign-Off

I completed the simulated threat hunt by investigating authentication logs, identifying a potential account compromise, uncovering disabled diagnostic logging and a misconfigured alert threshold, and confirming the anomaly through an Azure Workbook.
## Anomaly Visualization

![Sign-In Anomaly](find-the-anomaly/screenshots/sign-in-anomaly.png)

This sanitized visualization demonstrates how a spike
in failed authentication attempts stands out against
normal sign-in activity.
