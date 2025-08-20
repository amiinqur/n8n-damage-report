# Automated Damage Report Processor (n8n + Google Console)

## Overview
This project automates the processing of tenant-submitted damage reports. It assigns a relevant contractor and sends personalized emails to both the tenant and the contractor, saving time and improving communication efficiency.

## Goal
Automatically process damage reports, match them with the appropriate contractor, and notify all parties with AI-generated emails.

## Tools Used
- **n8n** – Automation platform for workflow orchestration  
- **Google Forms** – Input from tenants  
- **Google Sheets** – Contractor database  
- **Gmail** – Email notifications  
- **Google Gemini** – AI email generation  

## How It Works
1. A tenant submits a damage report via **Google Form**.  
2. n8n is triggered when a new row is added to the **response sheet**.  
3. The workflow looks up a **matching contractor** based on the damage type.  
4. AI classifies the contractor and **generates two personalized email templates**:  
   - **To Contractor:** Report details  
   - **To Tenant:** Contractor contact information  
5. n8n sends the emails automatically via **Gmail**.
