 # Home SOC Lab 1 – Splunk-Based Threat Detection

##  Objective
To build a hands-on home lab simulating a Security Operations Center (SOC) environment using Splunk SIEM, 
in order to practice log collection, dashboard creation, alert configuration, and basic threat detection.

## Tools Used
- **Splunk Enterprise / Splunk SIEM**
- **Splunk Universal Forwarder**
- **Ubuntu Server** (log source)

##  Setup Steps
1. Installed Splunk Enterprise on a dedicated machine to act as the central SIEM server.
2. Deployed the Splunk Universal Forwarder on an Ubuntu Server to collect system and application logs.
3. Configured the forwarder to send logs (auth logs, syslog, application logs) to the Splunk indexer in real time.
4. Verified log ingestion by checking indexed events in the Splunk search head.
5. Created custom dashboards to visualize log data (login attempts, system events, network activity).
6. Configured alert rules to trigger notifications on suspicious activity (e.g., multiple failed login attempts).

##  What I Did
- Ingested and indexed real-time logs from a Linux server into Splunk.
- Built dashboards to monitor authentication events and system activity.
- Created and tested alert rules for detecting anomalous or suspicious behavior.
- Practiced querying logs using **Splunk Search Processing Language (SPL)** to investigate events.
- Documented findings as part of incident analysis practice.

##  Key Learnings
- Gained practical understanding of how SIEM tools collect, index, and correlate log data.
- Learned how to write basic SPL queries for log analysis and threat hunting.
- Understood the importance of alert tuning to reduce false positives in a SOC environment.
- Strengthened knowledge of log sources (auth logs, syslogs) relevant to incident detection.

##  Notes
This lab was built and run in a home/practice environment for learning purposes, as part of ongoing 
cybersecurity skill development alongside CICSA training.
