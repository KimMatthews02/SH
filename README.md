# SH
# Static-website
# Azure Static Website Hosting with Blob Storage

![Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4?logo=microsoftazure&logoColor=white)
![Service](https://img.shields.io/badge/Service-Azure%20Blob%20Storage-0078D4)
![Architecture](https://img.shields.io/badge/Architecture-PaaS%20%7C%20Serverless-6A5ACD)
![Status](https://img.shields.io/badge/Lab-Completed-success)

## Project Overview

This lab demonstrates how to deploy a simple public-facing static website using **Azure Blob Storage static website hosting**. Instead of provisioning and maintaining a virtual machine or web server, the website's HTML content is stored in an Azure Storage Account and served through the static website endpoint.

The exercise introduces two important cloud concepts:

- **Platform as a Service (PaaS):** Azure manages the underlying storage infrastructure, availability, and service operations.
- **Serverless hosting:** No web server needs to be provisioned or administered for this static website. The service responds to requests for the stored website files.

> **Lab objective:** Create an Azure Storage Account, enable static website hosting, upload an `index.html` file to the automatically created `$web` container, and verify that the site is publicly accessible.

## Architecture

### High-level architecture diagram

```mermaid
flowchart LR
    U[User / Web Browser] -->|HTTPS request| E[Azure Static Website Primary Endpoint]
    E --> S[Azure Storage Account]
    S --> W["$web Container"]
    W --> H["index.html"]
    H -->|Website content over HTTPS| U
```

### Request flow

1. A user opens the website's primary static website endpoint in a browser.
2. Azure receives the HTTPS request at the Storage Account's static website endpoint.
3. Azure Static Website Hosting looks for the configured index document in the `$web` container.
4. The `index.html` file is returned to the browser.

### Azure resources

| Component | Purpose |
|---|---|
| Resource Group | Logical container used to organize the lab resource. |
| Storage Account | Provides the Azure Blob Storage service that hosts the website files. |
| `$web` container | Special container used by Azure Static Website Hosting to store website content. |
| `index.html` | Default page returned when a visitor opens the website endpoint. |
| Primary endpoint | Public HTTPS URL used to access the static website. |

## Technologies and Services

- Microsoft Azure
- Azure Resource Groups
- Azure Storage Account
- Azure Blob Storage
- Azure Static Website Hosting
- HTML and CSS
- Azure Portal

## Prerequisites
- [ ] Active Azure Subscription
- [ ] Access to the Azure Portal: <https://portal.azure.com/>.
- [ ] A text editor such as Visual Studio Code, Notepad, or TextEdit.


## Lab Configuration

| Setting | Example |
|---|---|
| Resource Group | rg-lab01-KimM |
| Azure Region | `East US` |
| Storage Account | `stlab01kimm` |
| Performance | Standard |
| Redundancy | Locally-redundant storage (LRS) |
| Static website hosting | Enabled |
| Index document | `index.html` |
| Error document | `404.html` (optional) |
| Website content container | `$web` |

## Implementation

### Phase 1: Create the Resource Group

1. Sign in to the [Azure Portal](https://portal.azure.com/).
2. Search for **Resource groups**.
3. Select **Create**.
4. On the **Basics** tab, select the Azure subscription.
5. Enter a resource group name, for example, rg-lab01-KimM.
6. Select **East US** as the region.
7. Select **Review + create**.
8. After validation succeeds, select **Create**.

### Phase 1: Resource Group Creation

![Resource Group](<New folder/Lab1_RG(3).png>)
![Resource Group](<New folder/Lab1_RG(4).png>)

**Purpose:** The Resource Group provides a logical boundary for organizing and managing the resources created for this lab.

![Resource group review](images/03-rg-review.png)
![Resource group created](images/04-rg-created.png)

### Phase 2: Create the Storage Account

1. In the Azure Portal, search for **Storage accounts**.
2. Select **Create**.
3. Configure the **Basics** tab:
   - **Subscription:** Select the subscription used in Phase 1.
   - **Resource group:** Select the Resource Group created in Phase 1.
   - **Storage account name:** Enter a globally unique name, such as `stlab01kimm`.
   - **Region:** Select **East US**.
   - **Performance:** Select **Standard**.
   - **Redundancy:** Select **Locally-redundant storage (LRS)**.
4. Select **Review + create**.
5. Review the configuration and wait for validation to complete.
6. Select **Create**.
7. When deployment completes, select **Go to resource**.

**Why Standard and LRS?** Standard performance and locally redundant storage are reasonable low-cost choices for a basic learning lab. LRS maintains copies within a single physical location in the primary region; it does not provide regional disaster recovery.

### Phase 3: Enable Static Website Hosting

1. Open the Storage Account.
2. Under **Data management**, select **Static website**.
3. Set **Static website** to **Enabled**.
4. Set **Index document name** to `index.html`.
5. Optionally set **Error document path** to `404.html`.
6. Select **Save**.
7. Copy the displayed **Primary endpoint** URL.

The endpoint will resemble:

```text
https://stlab01kimm.z13.web.core.windows.net/

```
### Phase 4: Create the Website

Create a file named `index.html` in your preferred text editor and add the following HTML:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Cloud Site</title>
    <style>
        body {
            font-family: sans-serif;
            text-align: center;
            margin-top: 50px;
            background-color: #f0f0f0;
        }

        h1 {
            color: #0078d4;
        }
    </style>
</head>
<body>
    <h1>Hello from the Cloud!</h1>
    <p>This site is hosted on Azure Blob Storage.</p>
    <p>Deployed by: Kim Matthews </p>
</body>
</html>
```
### Phase 5: Upload the Website Content

1. Return to the Storage Account in the Azure Portal.
2. Under **Data storage**, select **Containers**.
3. Open the automatically created **`$web`** container.
4. Select **Upload**.
5. Browse to the local `index.html` file.
6. Upload the file.
7. Confirm that `index.html` appears in the `$web` container.

**Purpose:** Azure Static Website Hosting serves website content from the `$web` container. The configured index document must be uploaded there for the root website URL to display the page.

### Phase 6: Validate the Deployment

1. Open a new browser tab.
2. Paste the Primary endpoint URL copied in Phase 3.
3. Press Enter.
4. Confirm that the page loads and displays:
   - **Hello from the Cloud!**
   - This site is hosted on Azure Blob Storage.
   - The deployment name you entered.
### Website content
![Azure Static Website successfully deployed](<New folder/Lab1_Final_Update.png>)

#### Validation checklist

- [ ] Resource Group was created successfully.
- [ ] Storage Account deployment completed successfully.
- [ ] Static website hosting is enabled.
- [ ] The index document is configured as `index.html`.
- [ ] The `$web` container exists.
- [ ] `index.html` is present in the `$web` container.
- [ ] The Primary endpoint loads the website over HTTPS.
- [ ] The expected page content is displayed.

## Security Considerations

This lab intentionally creates a public-facing website. Anyone who knows or discovers the endpoint can retrieve the published static content.

Consider the following controls and limitations:

- **Do not upload sensitive information.** Never store credentials, access keys, connection strings, private documents, personal data, or confidential configuration files in the public website container.
- **Understand public access.** Static website content is intended to be publicly readable through the website endpoint. Disabling anonymous access to ordinary blob containers is not a substitute for protecting content published through the static website endpoint.
- **Use HTTPS.** The Azure static website endpoint supports HTTPS. Use the HTTPS URL when testing and sharing the site.
- **Keep content minimal.** Publish only files intended for public distribution.
- **Review access and cost.** Monitor storage usage and transactions, and review the account configuration after the lab.
- **Know the service limitations.** Azure Storage static website hosting serves static content. It does not execute server-side application code or provide a built-in application server, database, or user authentication system for the site.

For a production website, evaluate requirements for a custom domain, TLS certificate management, content delivery, monitoring, access controls for administrative operations, and protection against web threats. A service such as Azure Front Door may be appropriate depending on the design.

## Troubleshooting

| Issue | Possible cause | Recommended check |
|---|---|---|
| Website endpoint does not load | Incorrect endpoint or static website hosting is disabled | Copy the Primary endpoint again from the Static website blade and confirm hosting is enabled. |
| 404 or resource not found | `index.html` is missing or uploaded to the wrong container | Confirm the file is in the `$web` container and the index document setting matches its filename. |
| File downloads instead of displaying | Incorrect file content or content-type metadata | Check that the file is valid HTML and that its content type is `text/html`. |
| Changes do not appear | Browser cache or upload did not replace the expected file | Refresh the page, try a private browser window, and verify the uploaded file. |
| Storage Account name is unavailable | Storage Account names must be globally unique | Choose another lowercase name containing only letters and numbers. |

## Cost and Resource Cleanup

This lab uses Standard performance and LRS to keep the configuration simple and economical. However, an Azure subscription may incur charges for stored data, operations, and data transfer. Free-tier eligibility and allowances vary. Review current pricing and your subscription's usage before deploying.

When you no longer need the lab, delete the Resource Group to remove the resources created for it:

1. In the Azure Portal, search for **Resource groups**.
2. Open the lab Resource Group, such as `rg-lab01-yourname`.
3. Select **Delete resource group**.
4. Enter the Resource Group name to confirm.
5. Confirm deletion.

**Warning:** Deleting a Resource Group deletes the resources inside it. Verify that it contains only resources you intend to remove.

## What I Learned

By completing this lab, I practiced:

- Creating and organizing Azure resources with Resource Groups.
- Provisioning an Azure Storage Account.
- Understanding the PaaS model and serverless static website hosting.
- Enabling Azure Static Website Hosting.
- Uploading and serving website files from the `$web` container.
- Identifying the public endpoint and validating website availability.
- Recognizing the security implications of publishing content publicly.
- Reviewing basic cloud cost and resource lifecycle considerations.

## Evidence and Screenshots

Add screenshots to an `images/` directory in this repository and update the links below. Remove any screenshots that contain subscription IDs, tenant IDs, personal information, access keys, or other sensitive details.

| Evidence | Screenshot |
|---|---|
| Resource Group created | `images/01-resource-group.png` |
| Storage Account overview | `images/02-storage-account.png` |
| Static website configuration and endpoint | `images/03-static-website-settings.png` |
| `$web` container with `index.html` | `images/04-web-container.png` |
| Website successfully loaded | `images/05-website-validation.png` |

## Repository Structure

```text
azure-static-website-lab/
├── README.md
├── index.html
└── images/
    ├── 01-resource-group.png
    ├── 02-storage-account.png
    ├── 03-static-website-settings.png
    ├── 04-web-container.png
    └── 05-website-validation.png
```

Create the `images/` directory and add your own screenshots. The filenames above are suggested names.

## References

- [Azure Storage static website hosting](https://learn.microsoft.com/azure/storage/blobs/storage-blob-static-website)
- [Create a storage account](https://learn.microsoft.com/azure/storage/common/storage-account-create)
- [Azure Blob Storage pricing](https://azure.microsoft.com/pricing/details/storage/blobs/)

---

**Project:** Azure Static Website Hosting with Blob Storage  
**Cloud Platform:** Microsoft Azure  
**Service Category:** Storage / PaaS / Static Website Hosting  
**Lab Type:** Beginner Cloud Infrastructure Lab


### Phase 2: Storage Account

![Storage Account](<New folder/Lab1_Storage_Blob(5).png>)

### Phase 3: Static Website Hosting

![Static Website](<New folder/Lab1_Phase3_Static(3).png>)

