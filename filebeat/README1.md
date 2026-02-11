ELK SIEM Home Lab: Windows Security Monitoring
This project demonstrates the setup of a functional SIEM (Security Information and Event Management) system using the Elastic Stack (ELK). It is designed to collect, parse, and visualize security logs from a Windows environment using Filebeat to monitor system events and failed login attempts.

🛠️ Tech Stack
Elasticsearch: Distributed search and analytics engine (Version 7.17.0).

Kibana: Data visualization and dashboarding (Version 7.17.0).

Docker: Containerization of the ELK server.

Filebeat: Lightweight log shipper for system security logs.

🚀 Prerequisites
Docker Desktop: Ensure WSL 2 is installed and the Docker Engine is running.

Filebeat 7.17.0: (Must match the ELK version for compatibility).

PowerShell: Run as Administrator to allow Filebeat to access system logs.

📦 Installation & Setup
1. Start the ELK Server
Navigate to the root directory containing your docker-compose.yml and run:

Verify that the containers are running in Docker Desktop. Access the Kibana dashboard at http://localhost:5601.

2. Configure Filebeat
Download the Filebeat 7.17.0 ZIP, extract it to the project folder, and rename it to filebeat. Edit filebeat.yml:

Kibana Host: Set setup.kibana.host: "localhost:5601".

Elasticsearch Output: Ensure hosts: ["localhost:9200"] is active.

3. Initialize the SIEM
In a PowerShell window (Administrator), run:

Note: The setup command loads the pre-built security dashboards into Kibana.

4. Run the Agent
Start Filebeat to begin shipping logs:

🛡️ SIEM in Action
To test the system, generate a failed login event on Windows:

Open a new terminal.

Run: runas /user:hacker cmd.

Enter a random password to trigger a Logon Failure (Event ID 4625).

View the results in Kibana under the [Filebeat System] SSH login attempts dashboard or the Discover tab.