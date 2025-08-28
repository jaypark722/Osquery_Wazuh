# Osquery and Wazuh Integration Exercise

## 1. Configuration and Integration Process

1. **Environment Setup**  
   - A virtual machine was prepared running Ubuntu 22.04 LTS with sufficient resources (4 CPUs, 12 GB RAM).  
   - Docker and standard system tools were installed to manage services and containerized applications.

2. **Osquery Installation and Configuration**  
   - Osquery version 5.18.1 was installed via the official repository.  
   - The Osquery daemon (`osqueryd`) was configured to run at startup using `systemctl`.  
   - The configuration file `/etc/osquery/osquery.conf` was modified to include critical tables:  
     - `processes` – monitor running processes  
     - `listening_ports` – track open network ports  
     - `scheduled_tasks` – track cron jobs and scheduled tasks  
   - Logging was enabled in a structured format to `/var/log/osquery/osqueryd.results.log`.

3. **Wazuh Manager and Agent Setup**  
   - Wazuh manager (v4.12.0) was installed and enabled to run at system startup.  
   - Wazuh agent was installed on the same VM and configured to communicate with the manager over the default port (55000).  
   - The agent was configured to read Osquery logs and parse them for security events.  
   - Custom decoders were created in Wazuh for Osquery-specific events to ensure correct parsing of structured JSON logs.

4. **Integration Verification**  
   - Basic Osquery queries (e.g., listing processes, open ports, users) were executed.  
   - These queries generated logs that were successfully forwarded to the Wazuh manager.  
   - Alerts were created in Wazuh based on suspicious or critical activities detected via Osquery logs.

---

## 2. Analysis of Logs and Alerts

- **Sample Observed Activities**:  
  - User logins/logouts  
  - Process creation and termination  
  - Changes in scheduled tasks  
  - Network connections on uncommon ports  

- **Alerting**:  
  - Alerts triggered in Wazuh for unauthorized process execution (e.g., unknown binaries in `/tmp`)  
  - Alerts triggered for changes to crontab or scheduled tasks  
  - Network anomalies (unexpected listening ports) were logged and alerted

- **Patterns Detected**:  
  - Normal activity had regular processes and scheduled tasks  
  - Alerts primarily highlighted abnormal or unauthorized activities  

- **Anomalies Observed**:  
  - Unexpected process executions were identified  
  - Network listening ports outside baseline were detected  
  - Certain scheduled tasks were modified without prior authorization

---

## 3. Summary and Key Observations

- **Integration**: The Osquery-Wazuh integration successfully monitored critical system activities in real time.  
- **Structured Logging**: Osquery logs in JSON format allowed Wazuh to efficiently parse, store, and alert on events.  
- **Custom Decoders**: Creating Wazuh decoders for Osquery logs ensured proper interpretation of system events.  
- **Security Insights**: Alerts provided insight into potential unauthorized activity, including rogue processes and changes to system tasks.
