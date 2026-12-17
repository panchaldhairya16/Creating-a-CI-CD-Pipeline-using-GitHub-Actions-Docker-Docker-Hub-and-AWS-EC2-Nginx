# CI/CD Pipeline Using GitHub Actions, Docker, Docker Hub, AWS EC2 & Nginx

## 2. Requirements

| Technology | Purpose |
|---|---|
| AWS EC2 Ubuntu | Hosting server |
| Git & GitHub | Source code management |
| GitHub Actions | CI/CD automation |
| Docker | Containerization |
| Docker Hub | Image registry |
| Nginx | Web server |

---

## 3. Step 1: Launch AWS EC2 Instance

Create an EC2 instance with the following configuration:

- **AMI:** Ubuntu Server 24.04 LTS
- **Instance Type:** t2.micro or eligible alternative
- **Key Pair:** Create and download a key pair
- **Storage:** 8–10 GB

### Configure Security Group

| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

### Connect to EC2

```bash
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

---

## 4. Step 2: Install Docker on EC2

Update the system packages:

```bash
sudo apt update
sudo apt upgrade -y
```

Install Docker:

```bash
sudo apt install docker.io -y
```

Start and enable Docker:

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

Give Ubuntu user Docker permissions:

```bash
sudo usermod -aG docker ubuntu
```

Reconnect to EC2 and verify Docker:

```bash
docker --version
docker ps
```

---

## 5. Step 3: Create GitHub Repository

Create a GitHub repository named:

`github-actions-docker-ec2-nginx`

### Project Structure

```text
github-actions-docker-ec2-nginx/
│
├── index.html
├── Dockerfile
└── .github/
    └── workflows/
        └── deploy.yml
```

### Create index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>DevOps CI/CD Project</title>
    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: #101827;
            color: white;
            padding-top: 100px;
        }
        h1 {
            color: #38bdf8;
        }
    </style>
</head>
<body>
    <h1>Welcome to My CI/CD Project!</h1>
    <h2>Deployed Using GitHub Actions</h2>
    <p>Docker + Docker Hub + AWS EC2 + Nginx</p>
</body>
</html>
```

---

## 6. Step 4: Create Dockerfile

Create a file named `Dockerfile`:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Dockerfile Explanation

1. Downloads the lightweight Nginx image.
2. Copies the HTML file into the Nginx web directory.
3. Exposes port 80.
4. Starts Nginx in the foreground.

---

## 7. Step 5: Configure Docker Hub

1. Visit [Docker Hub](https://hub.docker.com/).
2. Create an account or log in.
3. Create a repository named `my-cicd-website`.
4. Generate a Docker Hub access token.

Required credentials:

- Docker Hub username
- Docker Hub access token

---

## 8. Step 6: Configure GitHub Secrets

Navigate to:

**GitHub Repository → Settings → Secrets and variables → Actions → New repository secret**

Create the following secrets:

| Secret Name | Value |
|---|---|
| DOCKER_USERNAME | Your Docker Hub username |
| DOCKER_PASSWORD | Docker Hub access token |
| EC2_HOST | EC2 public IP |
| EC2_USERNAME | ubuntu |
| EC2_SSH_KEY | Your private PEM key contents |

> **Important:** Never upload your `.pem` private key directly to GitHub. Store its contents securely in GitHub Secrets.

---

## 9. Step 7: Create GitHub Actions Workflow

Create the following file:

`.github/workflows/deploy.yml`

### Workflow Process

1. Checkout the GitHub repository.
2. Build the Docker image.
3. Login to Docker Hub.
4. Push the Docker image to Docker Hub.
5. Connect to EC2 through SSH.
6. Pull the latest Docker image.
7. Stop and remove the old container.
8. Start the new Docker container.

### deploy.yml

```yaml
name: CI/CD Pipeline - Docker EC2 Nginx

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build Docker Image
        run: |
          docker build -t ${{ secrets.DOCKER_USERNAME }}/my-cicd-website:latest .

      - name: Push Docker Image
        run: |
          docker push ${{ secrets.DOCKER_USERNAME }}/my-cicd-website:latest

      - name: Deploy to AWS EC2
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            docker pull ${{ secrets.DOCKER_USERNAME }}/my-cicd-website:latest

            docker stop my-website || true
            docker rm my-website || true

            docker run -d \
              --name my-website \
              --restart unless-stopped \
              -p 80:80 \
              ${{ secrets.DOCKER_USERNAME }}/my-cicd-website:latest
```

---

## 10. Step 8: Push Code to GitHub

Open your local Ubuntu terminal and execute:

```bash
git init

git add .

git commit -m "Initial CI/CD project"

git branch -M main

git remote add origin https://github.com/YOUR_USERNAME/github-actions-docker-ec2-nginx.git

git push -u origin main
```

Now navigate to:

**GitHub Repository → Actions**

You should see your GitHub Actions workflow running.

---

## 11. Step 9: Verify Deployment

After the GitHub Actions workflow succeeds, open your browser:

```text
http://YOUR_EC2_PUBLIC_IP
```

Your website should now be accessible through the EC2 public IP.

### Verify Docker Container on EC2

```bash
docker ps
```

### Check Container Logs

```bash
docker logs my-website
```

### Check Nginx Response

```bash
curl http://localhost
```

---

## 12. Step 10: Test Automatic Deployment

Modify your `index.html` file.

**Before:**

```html
<h1>Welcome to My CI/CD Project!</h1>
```

**After:**

```html
<h1>My First Automated CI/CD Deployment!</h1>
```

Push the updated code:

```bash
git add .

git commit -m "Update website content"

git push origin main
```

### Automatic Deployment Process

Whenever you push new code to GitHub:

1. GitHub Actions automatically starts.
2. A new Docker image is built.
3. The image is pushed to Docker Hub.
4. GitHub Actions connects to AWS EC2.
5. The latest image is pulled.
6. The old container is replaced.
7. The updated website becomes accessible.

**Result:** Your website is automatically updated on AWS EC2 without manually logging into the server.

---

## 13. Project Outcome

Successfully implemented an automated CI/CD pipeline using:

- AWS EC2 (Ubuntu)
- Git & GitHub
- GitHub Actions
- Docker
- Docker Hub
- Nginx
- YAML
- SSH-based deployment

**Key Learning:** Automated Docker image building, image publishing, remote deployment, and continuous delivery of a static website using GitHub Actions.
