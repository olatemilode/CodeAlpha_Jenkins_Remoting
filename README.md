# CodeAlpha_Jenkins_Remoting — CodeAlpha DevOps Internship Task 2

A projecr demostrates setting up Jenkins Remoting by connecting a remote agent node to a Jenkins controller using Docker containers.


## Project Overview

| **Intern** | Olamide Folorunso 
| **Domain** | DevOps 
| **Task** | Task 2 — Jenkins Remoting  
| **Port** | 8081 

## Tools Used

- **Docker**
- **Jenkins (LTS)** 
- **Docker Compose** 
- **Jenkins Inbound Agent**
- **Linux/WSL** 
- **GitHub** 


### Architecture
- Jenkins Controller runs on port 8081, amanges jobs and nodes 
- jemkims Agent connects to controller via JNLP on port 50000, execute build jobs remotelyy

### Run the project
```bash
# Clone the repository
git clone https://github.com/olatemilode/CodeAlpha_Jenkins_Remoting.git
cd CodeAlpha_Jenkins_Remoting

# Build and start the controller
docker compose up -d --jenkins-controller

# Get the admin password
docker exec jenkins-controller cat /var/jenkins_home/secrets/initialAdminPassword

# Visit in browser
http://localhost:8081

# Update Jenkins secret in docker-compose.yml
docker compose up -d jenkins agent

# Verify agent is online
https://localhost:8081/computer/

# Result
Jobs are distributed to and exceuted on the remote agent node, confirmed by console output showing Building remotely on remote-01
