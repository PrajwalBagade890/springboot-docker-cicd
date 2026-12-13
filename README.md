# Spring Boot Docker CI/CD
Build and test a Java 21 REST API, publish a commit-SHA Docker image, deploy over SSH, run remote integration tests and notify Slack.

## Local run
Install Java 21 and Maven, then run `mvn clean test` and `mvn spring-boot:run`. Open http://localhost:8080/health. Alternatively run `docker build -t springboot-cicd:local .` then `docker run --rm -p 8080:8080 springboot-cicd:local`. Run `bash scripts/integration.sh` from Git Bash or Linux.

## GitHub setup
Create a public Docker Hub repository named `springboot-cicd` (for private images, configure Docker Hub read credentials on the VM beforehand). Create a Linux test VM with Docker Engine, Docker Compose v2, curl and SSH installed. The SSH user must have Docker access. Allow SSH from the runner and configure a deployment SSH key. Verify the server host key independently before saving its known_hosts entry. The app is intentionally bound to loopback; integration tests run on the VM itself.

In GitHub Settings > Secrets and variables > Actions, add repository secrets:
- DOCKERHUB_USERNAME: Docker Hub username (lowercase)
- DOCKERHUB_TOKEN: Docker Hub access token with write access
- VM_HOST: VM hostname or IP (SSH port 22)
- VM_USER: SSH username
- VM_SSH_KEY: dedicated private SSH key (noninteractive)
- VM_KNOWN_HOSTS: verified SSH known_hosts line for the VM
- SLACK_WEBHOOK_URL: Slack incoming webhook URL

Extract this ZIP, open the project folder in a terminal and run:
```bash
git init
git add .
git commit -m "Implement Docker CI/CD pipeline"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```
Create the empty GitHub repository first. Check the Actions tab for build, deploy and notify jobs. Docker Hub should show the full commit SHA tag. Slack should receive the outcome. The workflow can also be triggered manually.

## Verification
On VM: `docker ps`, `curl http://127.0.0.1:8080/health`, `bash ~/springboot-cicd/integration.sh`. Expected health: {"status":"UP"}. Capture actual Actions, Docker Hub and Slack screenshots for submission. No real credentials or deployment evidence are bundled. A failed integration test fails deployment; automatic rollback is not implemented.
