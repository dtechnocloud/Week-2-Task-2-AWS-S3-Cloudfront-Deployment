# Week-2-Task-2-AWS-S3-Cloudfront-Deployment
<div align="center">

# 🌐 AWS Static Website Deployment

### Amazon S3 + Amazon CloudFront

<img src="https://img.shields.io/badge/AWS-S3-orange?style=for-the-badge&logo=amazonaws" />
<img src="https://img.shields.io/badge/AWS-CloudFront-blue?style=for-the-badge&logo=amazonaws" />
<img src="https://img.shields.io/badge/Static-Website-success?style=for-the-badge" />
<img src="https://img.shields.io/badge/Internship-Week%202-green?style=for-the-badge" />

### 🚀 Hosting a Static Website on AWS using S3 and CloudFront CDN

</div>

---

## 📖 Project Overview

This project demonstrates how to deploy a static website using **Amazon S3** and improve content delivery performance using **Amazon CloudFront**.

The website files were uploaded to an S3 bucket configured for static website hosting. CloudFront was then integrated to provide global content delivery, HTTPS support, and faster website access through AWS edge locations.

---

## 🎯 Objective

The objective of this project was to:

✅ Create and configure an Amazon S3 bucket

✅ Host a static website using S3

✅ Configure public access permissions

✅ Enable Static Website Hosting

✅ Create and configure a CloudFront Distribution

✅ Deliver content securely over HTTPS

✅ Understand AWS Storage and CDN services

---

# 🏗 Architecture

```text
          User Browser
                │
                ▼
    ┌─────────────────────┐
    │  Amazon CloudFront  │
    │        CDN          │
    └──────────┬──────────┘
               │
               ▼
     ┌───────────────────┐
     │     Amazon S3     │
     │ Static Website    │
     └───────────────────┘
```

---

# ☁️ Services Used

| AWS Service | Purpose |
|------------|----------|
| Amazon S3 | Website Hosting |
| Amazon CloudFront | Content Delivery Network (CDN) |
| AWS IAM | Access Management |
| AWS Console | Resource Management |

---

# 📂 Website Files

```text
project/
│
├── index.html
├── style.css
├── assets/
│   └── images
│
└── README.md
```

---

# 🔥 Implementation Steps

## Step 1: Create S3 Bucket

Created a new S3 bucket for website hosting.

### Configuration

- Bucket Name: static-website-demo
- Region: AWS Preferred Region
- Public Access: Enabled

### 📸 Screenshot

```
<img width="1376" height="731" alt="S3-Creation" src="https://github.com/user-attachments/assets/0429fc0d-e1f9-4085-83ff-a60174ed5764" />

```

---

## Step 2: Upload Website Files

Uploaded project files to the bucket.

### Files Uploaded

- index.html
- style.css
- assets folder

### 📸 Screenshot

```
<img width="1376" height="731" alt="S3-ObjectUploaded" src="https://github.com/user-attachments/assets/5fe35095-7721-41fd-9679-9328a26e3c0f" />
<img width="1376" height="731" alt="S3-ObjectUploaded" src="https://github.com/user-attachments/assets/f5ff2bab-9d43-47c2-a418-06a2462a10a7" />


```

---

## Step 3: Enable Static Website Hosting

Enabled Static Website Hosting inside bucket properties.

### Configuration

| Setting | Value |
|----------|-----------|
| Hosting Type | Static Website |
| Index Document | index.html |

### 📸 Screenshot

```
<img width="1376" height="731" alt="S3-StaticWebHosting" src="https://github.com/user-attachments/assets/dd215df4-03ac-437c-ac65-b5e3b09ca631" />

```

---

## Step 4: Configure Bucket Policy

Granted public read access for website objects.

### Result

Users can access website content directly through the S3 Website Endpoint.

### 📸 Screenshot

```
<img width="1376" height="731" alt="S3-Permission" src="https://github.com/user-attachments/assets/ae06f5b3-5cad-4cbb-8e02-9893ae8ba0b6" />

```

---

## Step 5: Verify Website from S3 Endpoint

Accessed website using generated S3 endpoint URL.

### Result

✅ Website loaded successfully

### 📸 Screenshot

```
<img width="1920" height="1020" alt="Screenshot 2026-12-16 002924" src="https://github.com/user-attachments/assets/ed54dd97-5ab4-4ab6-b780-e69bc82850ff" />

```

---

## Step 6: Create CloudFront Distribution

Created a CloudFront Distribution using the S3 website endpoint as origin.

### Configuration

- Origin Domain: S3 Website Endpoint
- Viewer Protocol Policy: Redirect HTTP to HTTPS
- Default Root Object: index.html

### 📸 Screenshot

```
<img width="1376" height="731" alt="CDN-step4" src="https://github.com/user-attachments/assets/09827e41-19ed-4fc5-8695-5091122e71fa" />

```

---

## Step 7: Wait for Deployment and Set Permission of CND in S3

CloudFront status changed:

```text
Deploying
      ↓
Deployed
```

A unique CloudFront Domain Name was generated.

### 📸 Screenshot

```
<img width="1376" height="731" alt="CDN-Permission-IN-S3" src="https://github.com/user-attachments/assets/c318b700-2bcd-4152-a4dd-ab6d1f5ffbde" />

```

---

## Step 8: Access Website Through CloudFront

Opened CloudFront Domain URL.

### Result

✅ Website Accessible

✅ HTTPS Enabled

✅ Faster Content Delivery

### 📸 Screenshot

```
<img width="1920" height="1020" alt="CDN_finalHosting" src="https://github.com/user-attachments/assets/397b6aff-4096-4f55-9c79-5e6ebfcd98e2" />

```

---

# ✅ Project Outcomes

Successfully completed:

- S3 Bucket Creation
- Static Website Hosting
- Public Access Configuration
- Bucket Policy Management
- Website Deployment
- CloudFront Integration
- HTTPS Configuration
- CDN Content Delivery

---

# 📚 Learning Outcomes

Throughout this task I learned:

### Amazon S3

- Bucket Creation
- Object Storage
- Access Management
- Static Website Hosting

### Amazon CloudFront

- CDN Fundamentals
- Edge Location Concept
- Content Caching
- HTTPS Delivery

### Cloud Computing

- Hosting Web Applications
- Public Access Control
- Global Content Distribution
- Performance Optimization

---

# 🚧 Challenges Faced

| Challenge | Solution |
|------------|-----------|
| Access Denied Error | Updated Bucket Policy |
| Site Not Loading | Verified Index Document |
| CloudFront Delay | Waited for Deployment Completion |
| Permission Issues | Corrected Public Access Settings |

---

# 💻 Key Configuration Steps

### Static Website Hosting

```text
Bucket
 └── Properties
      └── Static Website Hosting
             └── Enable
```

### CloudFront Origin

```text
CloudFront
    │
    ▼
S3 Website Endpoint
```

---

# 📸 Screenshots

| No | Description |
|----|-------------|
| 1 | S3 Bucket Creation |
| 2 | Website Files Upload |
| 3 | Static Hosting Configuration |
| 4 | Bucket Policy |
| 5 | Website via S3 URL |
| 6 | CloudFront Distribution |
| 7 | CloudFront Deployment |
| 8 | Website via CloudFront URL |

---

# 🌟 Benefits of CloudFront

✅ Reduced Latency

✅ Faster Website Loading

✅ Global Content Distribution

✅ High Availability

✅ HTTPS Security

✅ Improved User Experience

---

# 📈 Real-World Use Cases

CloudFront is widely used for:

- Portfolio Websites
- Documentation Sites
- Company Landing Pages
- Blog Hosting
- Static Web Applications
- Media Content Delivery

---

# 👨‍💻 Author

**Dhruv Tailor**

Cloud Computing Intern

WeIntern Pvt Ltd

---

<div align="center">

### ⭐ AWS Static Website Deployment using Amazon S3 & CloudFront

Made with ☁️ AWS Cloud Services

</div>
