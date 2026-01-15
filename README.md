# Azure Storage Implementation – XYZ Corporation

## 📌 Overview
This project demonstrates hands-on usage of Azure Storage Services and related tools, including:
- Azure Storage Accounts
- Storage Explorer
- File Shares
- Blob Service
- Azure Table Storage
- Azure Data Factory
- AzCopy CLI

---

## ✔️ Task 1 – Create Storage Account & Connect Storage Explorer

### 🎯 Objectives
1. Create an Azure Storage Account  
2. Connect it using Storage Explorer

### 🛠 Steps Performed
- Logged into Azure Portal
- Created a new Storage Account with a globally unique name
- Selected:
  - Resource Group
  - Region
  - Redundancy (LRS)
- Completed deployment
- Installed and opened **Azure Storage Explorer**
- Signed in using Azure account
- Verified the newly created storage account visible in the explorer

### 🧪 Result
✔ Storage account successfully created and linked with Storage Explorer

---

## ✔️ Task 2 – Create File Share, Upload Blobs & Create Azure Table

### 🎯 Objectives
1. Create a File Share  
2. Upload files to Blob service  
3. Create an Azure Table & insert a record

### 🛠 Steps Performed

#### 📁 File Share
- Opened Storage Explorer → Selected the storage account
- Expanded **File Shares**
- Created a new file share
- Added folders/files using upload options

#### ☁️ Blob Service
- Expanded **Blob Containers**
- Created a container (private access)
- Uploaded multiple files (.txt, .png, .pdf etc.)

#### 📋 Azure Table
- Expanded **Tables**
- Created a table and named it
- Inserted one record using:
  - Partition Key
  - Row Key
  - Custom properties (Name, Dept, etc.)

### 🧪 Result
✔ File share created  
✔ Blob files uploaded  
✔ Azure Table record successfully inserted

---

## ✔️ Task 3 – Copy Blob Data Between Storage Accounts Using Data Factory

### 🎯 Objectives
1. Create two storage accounts with blob containers  
2. Upload data to Storage-1  
3. Copy data to Storage-2 using Azure Data Factory

### 🛠 Steps Performed

#### 🏗️ Setup
- Created two storage accounts: `storage1` and `storage2`
- Added one container to each

#### 📤 Upload Source Data
- Uploaded sample documents into **storage1 → container1**

#### 🔄 Azure Data Factory Copy
- Created a new Data Factory instance
- Launched **Author & Monitor (ADF Studio)**
- Built a **Copy Data pipeline**
  - Source: Blob container in `storage1`
  - Destination: Blob container in `storage2`
- Created required linked services (Storage Key or SAS)
- Ran pipeline → data transferred successfully

### 🧪 Result
✔ Data successfully copied from Storage1 to Storage2 via ADF  

---

## ✔️ Task 4 – Use AzCopy to Copy Blob Data

### 🎯 Objectives
1. Use existing storage accounts
2. Copy container data using AzCopy CLI

### 🛠 Steps Performed
- Installed AzCopy
- Generated SAS token for both containers
- Ran command:
- Verified blob contents in Storage2

### 🧪 Result
✔ Data transferred using AzCopy  
✔ End-to-end cross-account copy validated

---

## 🧰 Tools Used
- Azure Portal
- Azure Storage Explorer
- Azure Blob/File/Table services
- Azure Data Factory
- AzCopy CLI

---

## 🎉 Final Outcome
This project demonstrates:
- Storage account creation & management
- Blob, file share & table usage
- Data copy using GUI (ADF) and CLI (AzCopy)
- Real-world cloud data movement workflows

---

## 🚀 Optional Enhancements
- Enable lifecycle management on blob containers
- Configure RBAC/IAM for restricted access
- Add logging & monitoring using Storage Analytics
- Use Azure Functions for automated file processing
