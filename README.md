# Automated Web Deployment Lab

This project is a demonstration of a modern DevOps workflow. It features a static developer profile website that is automatically built and deployed using a CI/CD pipeline.

---

## Project Deliverables

- **Live Website:** [Click Here to View the Deployed Site](https://mominaarif23.github.io/SOM-Lab-01)
- **Source Code:** [GitHub Repository Link](https://github.com/mominaarif23/SOM-Lab-01)
- **Workflow Logic:** Found in `.github/workflows/deploy.yml`

---

## CI/CD Pipeline Architecture

This project utilizes **GitHub Actions** to eliminate manual deployment. The automation follows these specific stages:

1.  **Code Synchronization:** The runner initializes and checks out the source code from the `main` branch.
2.  **Environment Preparation:** The internal GitHub Pages action configures the runner to handle a static site deployment.
3.  **Artifact Creation:** The HTML and CSS files are bundled into a secure, compressed artifact.
4.  **Production Deployment:** The artifact is pushed to the GitHub Pages hosting server, making the changes live globally.

---

## The Deployment Process

To update this website, no FTP or manual uploading is required. The process is as follows:

- **Step 1:** Modify the code locally in VS Code.
- **Step 2:** Commit and push the changes to GitHub via Git.
- **Step 3:** A "Push Event" triggers the GitHub Actions runner.
- **Step 4:** Within approximately 30 seconds, the pipeline completes, and the live URL reflects the new changes.

---

**Developed for:** Software Quality Management Lab 01  
**Environment:** Windows 11 / VS Code / GitHub Actions
