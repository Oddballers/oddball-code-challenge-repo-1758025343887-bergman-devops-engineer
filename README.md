# oddball-code-challenge-repo-1758025343887-bergman-devops-engineer

# Coding Challenge

## Problem Description
Hi Josh! Welcome to the coding challenge for the DevOps Engineer position at Oddball. In this challenge, you will be tasked with creating a CI/CD pipeline for a sample application that demonstrates your understanding of best practices in the federal space. You will use GitHub Actions to automate the build, test, and deployment processes. This will involve working with a Docker container and provisioning infrastructure using Terraform.

Your goal is to ensure that the pipeline is efficient, secure, and well-documented, following the principles of Infrastructure as Code (IaC).

## Requirements
1. **CI/CD Pipeline**: Create a GitHub Actions workflow that:
   - Builds a Docker image for a sample application.
   - Runs unit tests using a testing framework of your choice (e.g., Jest, pytest).
   - Pushes the Docker image to a container registry (e.g., Docker Hub).
   - Deploys the Docker container to an AWS ECS service.
   
2. **Infrastructure as Code**: Using Terraform, define the infrastructure needed for the application, including:
   - An ECS Cluster
   - An RDS instance for a database
   - An S3 bucket for storing static files

3. **Documentation**: Document your workflow and Terraform scripts, explaining how to set them up and run them.

4. **Security**: Implement basic security practices, such as using IAM roles for ECS tasks and encrypting RDS connections.

## Technical Specifications
- **Sample Application**: You will be provided with a simple Node.js application.
- **Docker**: Use Docker to containerize the application.
- **Terraform**: Use Terraform for provisioning AWS services. 
- **GitHub Actions**: Create a workflow file in `.github/workflows/`.
- **Testing**: Ensure that automated tests are part of the CI pipeline.

## Evaluation Criteria
- **Functionality**: Does the CI/CD pipeline build, test, and deploy the application correctly?
- **Code Quality**: Is the code well-structured, clean, and follows best practices?
- **Documentation**: Is there clear and concise documentation that guides users through the setup?
- **Security**: Are security considerations effectively implemented?
- **Efficiency**: Does the CI/CD pipeline execute in a timely manner?
  
## Submission Instructions
1. Fork the provided repository (link to repository).
2. Implement the CI/CD pipeline and Terraform scripts as specified.
3. Document your work thoroughly in the `README.md`.
4. Push your changes to your forked repository.
5. Submit a pull request to the original repository for review.

## Starter Code Files
You will find below a few starter code files that contain bugs. Your task is to identify and fix them as you implement the CI/CD pipeline.

### `Dockerfile`
```dockerfile
# Dockerfile
FROM node:14

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

# Bug: The command should be changed from "start" to "run" to work properly
CMD ["npm", "start"]
```

### `app.js`
```javascript
// app.js
const express = require('express');
const app = express();
const port = process.env.PORT || 3000;

app.get('/', (req, res) => {
    res.send('Hello World!');
});

// Bug: The server should listen on the specified port
app.listen(port, () => {
    console.log(`Server running at http://localhost:${port}`);
});
```

### `terraform/main.tf`
```hcl
# Terraform configuration
provider "aws" {
  region = "us-west-2"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster"
}

# Bug: Missing RDS instance configuration
resource "aws_rds_instance" "default" {
  identifier = "my-db"
  engine     = "mysql"
  instance_class = "db.t2.micro"
  allocated_storage = 20
  username = "admin" # Change to a more secure username
  password = "password" # Change to a more secure password
}
```

### `github/workflows/ci-cd.yml`
```yaml
# GitHub Actions workflow
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Build Docker image
        run: docker build -t my-app .

      - name: Run tests
        run: npm test # Bug: Ensure tests are defined in package.json

      - name: Push Docker image
        run: docker push my-app:latest # Bug: Ensure authentication is handled
```

---

Good luck, Josh! We're excited to see your approach to building a robust CI/CD pipeline.