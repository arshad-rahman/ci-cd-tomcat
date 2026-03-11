# ci-cd-tomcat
Automated Jenkins pipeline that builds a Java WAR, creates a Docker image, pushes it to ECR, and triggers a controlled rolling deploy across Auto Scaling instances using AWS SSM.
