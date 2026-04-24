# 🚚 Delivery Time Estimator (DevOps Enabled)

A Machine Learning project that predicts delivery ETA based on distance, traffic, and time. This project is now **DevOps-enabled** with a Jenkins CI/CD pipeline!

## 🚀 DevOps & CI/CD

This project uses **Jenkins** to automate the build and deployment process. Here’s how it works:

### How CI/CD works in this project:
### Intelligent Delivery Lifecycle:
The `Jenkinsfile` in the root directory manages an expanded 8-stage workflow:
1. **Source Synchronization**: Fetching code from Git.
2. **Code Integrity Scan**: Automated linting and quality checks.
3. **Security Firewall**: Dependency vulnerability scanning.
4. **Environment Synthesis**: venv and dependency orchestration.
5. **Data Schema Validation**: Ensuring data consistency.
6. **Model Profiling**: Validating ML model serialization.
7. **Simulation Testing**: Stress-testing the /predict endpoint.
8. **Cloud Gateway Sync**: Finalizing deployment gateway.

## 📊 Aesthetic Pipeline Visualization UI

The project features a high-end **Glassmorphic Dashboard** to monitor your CI/CD status:
- **Premium Design**: Dark-mode aesthetic with neon accents and blur effects.
- **Informative Stages**: Each stage includes a detailed description of the DevOps process.
- **Dynamic Updates**: Uses the `/pipeline-status` API for live tracking.

---

## 🛠️ How to run it locally

1. **Clone the Repo**:
   ```bash
   git clone https://github.com/akshataik05/delivery_app.git
   cd delivery_app
   ```
2. **Install Requirements**:
   ```bash
   py -m pip install -r requirements.txt
   ```
3. **Run the App**:
   ```bash
   py app.py
   ```

## ⚙️ Setting up Jenkins

To use the `Jenkinsfile` on your Jenkins server:
1. Create a new **Pipeline** job in Jenkins.
2. Under **Pipeline** -> **Definition**, select **Pipeline script from SCM**.
3. Choose **Git** and enter your repository URL: `https://github.com/akshataik05/delivery_app.git`.
4. Ensure the **Script Path** is set to `Jenkinsfile`.
5. Save and click **Build Now**.

---

*Note: This pipeline is configured for **Windows** agents using `bat` commands. If using a Linux agent, you would need to change `bat` to `sh`.*
