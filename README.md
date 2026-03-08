# SSH Log Analysis with Splunk

## Overview

This project was a lab I performed where I practiced using Splunk to analyze SSH logs.  

The goal was to ingest a JSON log dataset and explore it using basic Splunk Processing Language (SPL) queries. In the end, I analyzed the logs to identify login activity, failed authentication attempts, and potentially suspicious SSH connections.

## Tools
- Splunk Enterprise
- SPL (Search Processing Language)

## Dataset
SSH logs were uploaded from a JSON file (`ssh_logs.json`) and indexed under `ssh_logs`.

Key fields analyzed:
- `event_type`
- `id.orig_h` (source IP)
- `id.resp_h` (destination host)

## Example Queries

1. Count events by type:
`
index=ssh_logs | stats count by event_type
`

2. Failed login attempts by IP:
`
index=ssh_logs event_type="Failed SSH Login" | stats count by id.orig_h
`

3. Successful SSH logins:
`
index=ssh_logs event_type="Successful SSH Login" | stats count by id.orig_h, id.resp_h
`

4. Connections without authentication:
`
index=ssh_logs event_type="Connection Without Authentication" | timechart count by id.orig_h
`

## Screenshots

1. This query provides an overview of the types of SSH events present in the logs.

![Events](screenshots/event-type-distribution.png)

2. Identifying source IP addresses generating failed login attempts

![Failed-Login](screenshots/failed-logins-by-ip.png)

3. Detect repeated authentication failures that may indicate brute-force activity

![brute-force](screenshots/brute-force-detection.png)

4. Analyzed SSH connections where authentication did not occur (`index=ssh_logs event_type="Connection Without Authentication" | stats count by id.orig_h`) and then created a timechart to monitor this activity over time

![timeframe](screenshots/unauthenticated-connections-timechart.png)


## Key Findings
- Multiple failed SSH authentication attempts were detected from specific source IP addresses.
- Successful SSH logins were observed from several source hosts.
- Repeated authentication failures suggest possible brute-force attempts.
- Some SSH connections occurred without authentication, which may indicate scanning activity.