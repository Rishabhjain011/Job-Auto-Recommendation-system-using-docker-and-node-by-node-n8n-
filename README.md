# Job_Automation_Workflow

This project is an end-to-end job search automation system built using n8n.
It automatically fetches job postings, matches them with your resume, generates personalized cover letters, saves results in Google Sheets, and emails you the best job recommendations every day.

<img width="1904" height="982" alt="Screenshot 2025-08-21 214201" src="https://github.com/user-attachments/assets/9a3e8a6b-b527-4891-8c7a-440bd44c864b" />

## Google Sheet Showing Jobs Getting appending 

<img width="1907" height="798" alt="Screenshot 2025-08-21 214229" src="https://github.com/user-attachments/assets/40f5e3bc-2504-4465-984c-4cee5623a090" />

---

## ⚙️ Workflow Overview

The automation consists of the following steps:

- **Schedule Trigger ⏰**

Runs automatically every morning at 10 AM.

- **Fetch Job Listings 🌐**

Uses RSS to get fresh job postings from Linkedin.

- **Clean & Simplify Data 🧹**

Uses Google Gemini AI to structure raw job data into clean JSON.

- **Resume Integration 📄**

Adds your resume text into the workflow for personalized matching.

- **Match & Personalize 🤖**

Gemini AI gives each job a match score (1–5).

Generates a custom cover letter tailored to the job.

- **Format Output 🔧**

Ensures AI response is valid JSON for further processing.

- **Save to Google Sheets 📊**

Stores job title, company, description, salary, cover letter, match score, and links.

- **Sort Jobs 🏆**

Sorts results by match score so the best jobs are always on top.

- **Prepare Email Summary ✉️**

Creates a neat job summary with links.

- **Send Email 📬**

Delivers daily job recommendations to your Gmail inbox.

---

## 🛠️ Tech Stack

- **n8n** – Workflow automation platform

- **APIs** – RSS 

- **AI** – Google Gemini (for data cleaning, matching, and cover letters)

- **Google Sheets** – Stores structured job data

- **Gmail API** – Sends automated daily job recommendations

## 📂 Project Structure

- my_workflow2.json   **# Exported n8n workflow file**

- README.md                      **# Documentation**

---

## **📧 Example Email Output**

<img width="834" height="613" alt="Screenshot 2025-08-21 214318" src="https://github.com/user-attachments/assets/b52471e1-39e8-470c-82e9-edc1ca2158c4" />



---

## **🎯 Benefits**

- Saves hours of manual job searching.

- Provides personalized cover letters instantly.

- Keeps your applications consistent and professional.

- Can be customized for any role, location, or industry.
