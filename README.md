Project Overview :

This project demonstrates an automated Blue-Green deployment strategy using Jenkins, Docker, Nginx and AWS EC2.
The objective is to deploy new application versions without downtime by maintaining two separate environments: Blue and Green.
Jenkins automates the build and deployment process, Docker manages application containers, and Nginx handles traffic switching between environments.

Technologies Used :
AWS EC2,
Jenkins,
Docker,
Docker Hub,
Nginx,
Git & GitHub,
Linux / Ubuntu,
Shell Scripting

Architecture :
Developer → GitHub → Jenkins → Docker Build → Docker Hub → AWS EC2 → Nginx → Application

Project Features :
Automated CI/CD pipeline using Jenkins.
Docker image creation and push to Docker Hub.
Blue and Green application environments.
Nginx reverse proxy for traffic management.
Automated traffic switching.
Application health checks.
Rollback capability.
Zero-downtime deployment strategy.

Project Structure :

jenkins-blue-green/
│
├── Jenkinsfile
├── Dockerfile
├── index.html
├── scripts/
│   └── deploy.sh
├── nginx/
│   └── active-upstream.conf
└── README.md

<img width="936" height="76" alt="Screenshot 2026-12-12 000825" src="https://github.com/user-attachments/assets/7aa2fbaa-449d-4899-8531-b2c7c8536ff2" />

<img width="1888" height="652" alt="Screenshot 2026-12-12 000106" src="https://github.com/user-attachments/assets/211155e3-1767-40d6-9ef0-e4271f4ae25e" />

<img width="718" height="72" alt="Screenshot 2026-12-12 000702" src="https://github.com/user-attachments/assets/ed4acd5d-8cf1-4be0-a68e-e72412c51fdb" />


