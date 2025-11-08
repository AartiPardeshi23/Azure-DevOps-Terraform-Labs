# Lab 3: Develop Custom Azure DevOps Extension

## 🎯 Objective

-   Build a custom extension
-   Package & publish it
-   Install into Azure DevOps

------------------------------------------------------------------------

## 🧠 Theory

-   Azure DevOps Extensions are built using:
    -   Node.js
    -   tfx-cli (Azure DevOps extension tool)
    -   Manifest file `vss-extension.json`

------------------------------------------------------------------------

## 🧪 Step-by-Step Lab

### ✅ Step 1: Install Tools

``` sh
npm install -g tfx-cli
```

------------------------------------------------------------------------

### ✅ Step 2: Create Project Folder

``` sh
mkdir my-ado-extension
cd my-ado-extension
```

------------------------------------------------------------------------

### ✅ Step 3: Create Extension Manifest

Create `vss-extension.json`

``` json
{
  "manifestVersion": 1,
  "id": "sample-extension",
  "version": "1.0.0",
  "name": "My Custom ADO Extension",
  "publisher": "YOUR_PUBLISHER_ID",
  "targets": [
    { "id": "Microsoft.VisualStudio.Services" }
  ],
  "description": "My first custom Azure DevOps extension"
}
```

------------------------------------------------------------------------

### ✅ Step 4: Package Extension

``` sh
tfx extension create --manifest-globs vss-extension.json
```

✔ Generates `.vsix` file

------------------------------------------------------------------------

### ✅ Step 5: Publish to DevOps

``` sh
tfx extension publish --manifest-globs vss-extension.json --share-with YOUR_ORG
```

------------------------------------------------------------------------

### ✅ Step 6: Install in Azure DevOps

1.  Go to **Organization Settings → Extensions**
2.  Install your published extension

------------------------------------------------------------------------

## ✅ Expected Output

✔ Extension appears in DevOps\
✔ Successfully installed 🎉
