# 🚀 React App CI/CD with Blue-Green Deployment using Azure DevOps & Azure App Service

This project demonstrates a **production-grade CI/CD pipeline** for deploying a React application to **Azure App Service (Linux)** using **Blue-Green deployment** strategy.
The pipeline is built using **Azure DevOps YAML** and includes:

* Automated Build & Artifact Packaging
* Blue–Green Deployment (Staging → Production Swap)
* Manual Pre-Deployment Approval
* Linux App Service using Node.js
* Custom Startup Command for Static React Builds

---

## 📌 Project Architecture

```
React App → Azure DevOps Pipeline → Build Stage → Staging Slot → Approval → Swap → Production Slot
```

### 💡 Blue–Green Deployment Flow

1. Code pushed to `main`
2. Pipeline builds the React app
3. Artifact is deployed to **Staging slot**
4. A **manual approval** gate appears in Azure DevOps
5. Upon approval → The staging slot is swapped with the production slot
6. Zero-downtime deployment 🚀

---

## 🏗️ Technologies Used

### **Frontend**

* React.js
* Node.js (v22 for build)

### **Cloud**

* Azure App Service (Linux)
* Deployment Slot: `staging`, `production`

### **DevOps**

* Azure DevOps YAML Pipelines
* Azure Service Connection: **pranav-service-connection**
* Blue-Green deployment via slot swap

---

## 🧱 Pipeline Features

### ✔️ Build Stage

* Installs dependencies
* Builds React project
* Archives `build` folder
* Publishes `react.zip` as artifact

### ✔️ Deploy Stage (Staging)

* Downloads artifact
* Deploys zip to **staging slot**
* Uses PM2 startup command:

  ```
  pm2 serve /home/site/wwwroot --no-daemon --spa
  ```

### ✔️ Manual Hold (Approval)

* Before swapping slots, Azure DevOps prompts for approval

### ✔️ Production Stage

* After approval, staging slot is **swapped** with production
* Ensures zero downtime

---

## ⚙️ Folder Structure

```
/
├── src/
├── public/
├── package.json
├── azure-pipelines.yml
└── README.md
```

---

## 🔧 Requirements

Before running the pipeline, ensure:

* Azure App Service (Linux) is created

  * Name: **pranav-login-page**
  * Resource Group: **pranav-rg**
  * Node version: **22**
* Deployment Slot **staging** is created
* Service Connection created:

  * Name: **pranav-service-connection**
* Two Azure DevOps Environments:

  * **staging**
  * **production**

---

## ▶️ Running the Pipeline

1. Commit and push to `main`
2. Pipeline automatically starts
3. Wait for build to complete
4. Deployment goes to **staging**
5. Approve the environment change
6. Production becomes active instantly 🎉

---

## 🌐 Deployment Details

### **Startup Command (Linux App Service)**

Used to serve static React build:

```
pm2 serve /home/site/wwwroot --no-daemon --spa
```

### **Artifact Produced**

```
react.zip
```

### **Deployment Type**

```
OneDeploy for Linux
```

---

## 📝 Future Enhancements

* Add automated UI tests (Cypress / Playwright)
* Add quality gates (SonarCloud)
* Add multi-environment support (Dev → QA → Stage → Prod)
* Integrate monitoring dashboards (App Insights)

---

## 🤝 Contributing

Contributions are welcome!
Feel free to fork the repo, open issues, or submit PRs.

---

## ⭐ Show Your Support

If this project helped you, consider giving it a ⭐ on GitHub!