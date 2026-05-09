# Guide Questions & Answers

## 1. What role does the Dockerfile play in containerization?
 The Dockerfile is a set of instructions used to build a Docker image. It defines what environment the application needs, what files to include, and what command to run. It helps ensure the app runs the same way in any system.

## 2. Why are Docker containers lighter than virtual machines?
Containers are lighter because they share the host operating system instead of installing a full OS like virtual machines. They only include the application and its needed files, making them smaller and faster.

## 3. What happens when the container finishes execution?
When the program inside the container finishes running, the container automatically stops. It can still be viewed later unless it is removed manually.