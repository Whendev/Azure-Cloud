# Lab 01: Hosting Your First Static Website in Azure

[Watch me build this in Azure](https://www.loom.com/share/b369038890924c4cbc6780b8cf9f9a42)

## Table of Contents

- [1. Objective](#1-objective)
- [2. Architecture](#2-architecture)
  - [How it works](#how-it-works)
  - [Request flow](#request-flow)
- [3. Skills Demonstrated](#3-skills-demonstrated)
- [4. Prerequisites](#4-prerequisites)
- [5. Naming Convention](#5-naming-convention)
- [6. Step-by-Step Deployment](#6-step-by-step-deployment)
  - [Phase 1: Create the Resource Group](#phase-1-create-the-resource-group)
  - [Phase 2: Create the Storage Account](#phase-2-create-the-storage-account)
  - [Phase 3: Enable Static Website Hosting](#phase-3-enable-static-website-hosting)
  - [Phase 4: Create the Website Files](#phase-4-create-the-website-files)
  - [Phase 5: Upload the Content](#phase-5-upload-the-content)
- [7. Validation](#7-validation)
- [8. Security Considerations](#8-security-considerations)
- [9. Troubleshooting](#9-troubleshooting)
- [10. Clean Up](#10-clean-up)
  
## 1. Objective

Deploy a public-facing website using Azure Blob Storage static website hosting for your small business selling custom keyboards.

This lab introduces:

- **PaaS (Platform as a Service):** Azure runs the infrastructure (servers, patching, scaling), so you only manage the content.
- **Serverless hosting:** there are no VMs (Virtual Machines) or web servers to build, secure or maintain.
- **Azure resource organization:** using resource groups and a consistent naming convention.

## 2. Architecture

![Lab 01 Azure architecture](architecture.png)

### How it works

| Component | Role |
| --- | --- |
| Resource group | A logical folder that holds every resource for this lab, so it can all be deleted at once. |
| Storage account | The Azure service that stores the website files. |
| `$web` container | A special container Azure creates when static website hosting is turned on. Only files in here are served as the website. |
| Static website endpoint | The public URL (`*.web.core.windows.net`) that visitors use to reach the site over HTTPS. |

### Request flow

1. A visitor opens the static website endpoint URL in their browser.
2. Azure looks for the requested file in the `$web` container (for example `index.html`).
3. Azure returns the file. If the file doesn’t exist, it returns `404.html` instead.

## 3. Skills Demonstrated

- Creating and organizing Azure resources with resource groups
- Provisioning an Azure storage account and choosing performance and redundancy options
- Configuring static website hosting on Blob Storage
- Uploading content to a blob container
- Applying a naming convention for consistent, repeatable deployments
- Troubleshooting common deployment errors
- Cost control by cleaning up resources after the lab

## 4. Prerequisites

- An active Azure subscription (Free Tier works)
- Access to the [Azure Portal](https://portal.azure.com)
- A basic text editor (Notepad, TextEdit or VS Code)

## 5. Naming Convention

Using the same names every time makes the lab easy to repeat and easy to clean up.

| Resource | Value used in this lab |
| --- | --- |
| Resource group | `rg_website_ww` |
| Location | East US |
| Storage account | `stwebsiteww` |

## 6. Step-by-Step Deployment

### Phase 1: Create the Resource Group

1. Sign in to the [Azure Portal](https://portal.azure.com).
2. In the top search bar, search for **Resource groups**.
3. Click **+ Create**.
4. On the **Basics** tab, select your subscription, enter `rg_website_ww` and select **(US) East US**.
5. Click **Review + create**, then **Create**.

### Phase 2: Create the Storage Account

1. Search for **Storage accounts**.
2. Click **+ Create**.
3. On the **Basics** tab, enter:
   - Resource group: `rg_website_ww`
   - Storage account name: `stwebsiteww`
   - Region: **(US) East US**
   - Performance: **Standard**
   - Redundancy: **Locally-redundant storage (LRS)** (cheapest option for labs)
4. Click **Review + create**, wait for validation to pass, then click **Create**.
5. When deployment finishes (about 30 seconds), click **Go to resource**.

### Phase 3: Enable Static Website Hosting

1. In the storage account’s left menu, under **Data management**, click **Static website**.
2. Switch **Static website** to **Enabled**.
3. Set **Index document name** to `index.html`.
4. Set **Error document path** to `404.html`.
5. Click **Save**.
6. Copy the **Primary endpoint** URL that appears. This is the website’s public address, for example `https://stwebsiteww.z13.web.core.windows.net/`.

### Phase 4: Create the Website Files

Create a file named `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Cloud Site</title>
    <style>
        body { font-family: sans-serif; text-align: center; margin-top: 50px; background-color: #f0f0f0; }
        h1 { color: #0078d4; }
    </style>
</head>
<body>
    <h1>Hello from the Cloud!</h1>
    <p>This site is hosted on Azure Blob Storage.</p>
    <p>Deployed by: [Your Name]</p>
</body>
</html>

```

Create a file named `404.html` so visitors see a friendly page when something isn’t found:

```html
<!DOCTYPE html>
<html>
<head><title>Page Not Found</title></head>
<body style="font-family: sans-serif; text-align: center; margin-top: 50px;">
    <h1>404 - Page Not Found</h1>
    <p>That page doesn't exist. <a href="/">Go back home</a>.</p>
</body>
</html>
```

### Phase 5: Upload the Content

1. In the storage account’s left menu, under **Data storage**, click **Containers**.
2. Open the `$web` container (Azure created it automatically in Phase 3).
3. Click **Upload**.
4. Select `index.html` and `404.html`.
5. Click **Upload**.

## 7. Validation

1. Open a new browser tab.
2. Paste the Primary endpoint URL from Phase 3 and press Enter.
3. Expected result: the website is reachable.
4. Test the error page: add `/doesnotexist` to the end of the URL. You should see the custom 404 page.

## 8. Security Considerations

Even a simple static site is a public-facing resource, so it’s worth knowing what is exposed and how it’s protected.

| Area | What to know | Recommendation |
| --- | --- | --- |
| Public exposure | Everything in the `$web` container can be read by anyone on the internet. | Never upload secrets, API keys, credentials or internal documents to `$web`. |
| Encryption in transit | The default `*.web.core.windows.net` endpoint supports HTTPS. | Keep **Secure transfer required** enabled and set Minimum TLS (Transport Layer Security) version to 1.2. |
| Anonymous blob access | The static website endpoint serves `$web` content even when anonymous access to blob containers is turned off. | Leave **Allow Blob anonymous access** disabled so the other containers stay private. |
| Access to manage the site | Anyone with write access to the storage account can change the website. | Use least privilege with Azure RBAC (Role-Based Access Control) and protect admin accounts with MFA (Multi-Factor Authentication). |
| Account keys | Storage account access keys give full control of the account. | Don’t share or commit keys to GitHub. Rotate them if they are ever exposed. |
| Custom domains | The static website endpoint alone does not support HTTPS on a custom domain. | Put Azure Front Door or a CDN (Content Delivery Network) in front of the site for custom-domain HTTPS and a WAF (Web Application Firewall). |
| Accidental deletion | Files can be deleted or overwritten by mistake. | Enable blob soft delete in production. |

## 9. Troubleshooting

| Issue | Likely cause | Fix |
| --- | --- | --- |
| 404 – The requested content does not exist | File name is wrong. Azure is case-sensitive. | Name the file exactly `index.html` (not `Index.html` or `index.txt`). |
| 404 – The requested content does not exist | File was uploaded to the wrong container. | Upload the file to the `$web` container. |
| Storage account name is already taken | Names must be unique across all of Azure. | Add numbers to the end, e.g. `stwebsiteww123`. |
| Old version of the page still shows | Browser cache. | Hard refresh (Ctrl + F5) or open the URL in a private window. |

## 10. Clean Up

Deleting the resource group deletes everything created in this lab and stops any charges.

1. Go to **Resource groups**.
2. Click `rg_website_ww`.
3. Click **Delete resource group**.
4. Type the resource group name to confirm.
5. Click **Delete**.
