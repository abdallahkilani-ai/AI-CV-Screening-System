# 🤖 AI CV Screening System

![OpenAI](https://img.shields.io/badge/OpenAI-GPT-green)
![n8n](https://img.shields.io/badge/n8n-Automation-orange)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow)
![Google Sheets](https://img.shields.io/badge/Google-Sheets-success)
![Looker Studio](https://img.shields.io/badge/Looker-Studio-blue)
![License](https://img.shields.io/badge/License-MIT-blue)

An AI-powered Applicant Tracking System (ATS) built with **n8n**, **OpenAI**, **JavaScript**, **Google Sheets**, **Gmail**, and **Looker Studio**.

The system automatically analyzes uploaded CVs, compares them with Job Descriptions, evaluates candidates using AI, calculates Candidate & Match Scores, sends automated emails, stores recruitment data, and provides an interactive HR analytics dashboard.

---

# 🎥 Project Demo

### Live Workflow Preview

![AI CV Screening Demo](docs/demo.gif)


# ✨ Features

- 📄 Automatic CV PDF extraction
- 🤖 AI-powered CV analysis using OpenAI
- 🎯 Job Description matching
- 📊 Candidate Score calculation
- 📈 Match Score calculation
- 🏆 Automatic candidate level classification
- ✅ Interview / Rejected decision
- 📧 Automated Gmail notifications
- 📑 Google Sheets integration
- 📊 Interactive HR Dashboard
- 🧠 Skills analysis (Matched Skills & Missing Skills)
- 📋 Interview question generation
- 💼 Suitable role recommendations

---

# 🛠 Technologies

| Category | Technologies |
|-----------|--------------|
| Automation | n8n |
| AI | OpenAI GPT |
| Programming | JavaScript |
| Email | Gmail API |
| Database | Google Sheets |
| Dashboard | Looker Studio |
| File Processing | PDF Extract |
| Cloud | Google Workspace |

---

# ⚙️ Workflow

1. Candidate submits the application form.
2. CV PDF is uploaded.
3. PDF text is extracted automatically.
4. OpenAI analyzes the candidate's CV.
5. CV is compared against the Job Description.
6. Candidate Score is calculated.
7. Match Score is calculated.
8. Candidate Level is generated.
9. Hiring decision is made.
10. Personalized Interview or Rejection email is sent.
11. Candidate information is stored in Google Sheets.
12. HR Dashboard updates automatically.

---

# 📊 Dashboard

Interactive HR Dashboard built with **Looker Studio**.

Features include:

- Total Candidates
- Average Match Score
- Average Candidate Score
- Status Distribution
- Candidate Table
- Skills Analysis
- Interactive Filters

![Dashboard](docs/dashboard.png)

---

# 📝 Application Form

Candidates upload their CVs and provide the target Job Description.

![Application Form](docs/application-form.png)

---

# 📧 Automated Emails

## Interview Email

![Interview Email](docs/interview-email.png)

---

## Rejection Email

![Rejection Email](docs/rejection-email.png)

---

# 📊 Google Sheets Database

All candidate information is automatically stored for HR review.

Stored data includes:

- Candidate Information
- Candidate Score
- Match Score
- Candidate Level
- Hiring Status
- Recommendation
- Matched Skills
- Missing Skills

![Google Sheets](docs/google-sheets.png)

---

# 🔄 n8n Workflow

The complete automation workflow.

![Workflow](docs/workflow.png)

---

# 🏗 System Architecture

```text
                        Candidate
                            │
                            ▼
                  Application Form
                            │
                            ▼
                      Upload CV PDF
                            │
                            ▼
                 Extract Text From PDF
                            │
                            ▼
                  OpenAI AI Analysis
                            │
             Compare With Job Description
                            │
                            ▼
        Candidate Score • Match Score • Level
                            │
                            ▼
                  Hiring Decision (IF)
                     ┌─────────────┐
                     ▼             ▼
                Interview      Rejected
                     │             │
                     ▼             ▼
              Gmail Notification
                     │
                     ▼
              Google Sheets Database
                     │
                     ▼
           Looker Studio Dashboard
```

---

# 📁 Project Structure

```text
AI-CV-Screening-System
│
├── README.md
├── workflow.json
├── prompts.md
├── LICENSE
└── docs
    ├── demo.gif
    ├── demo.mp4
    ├── workflow.png
    ├── dashboard.png
    ├── application-form.png
    ├── interview-email.png
    ├── rejection-email.png
    └── google-sheets.png
```

---

# 🚀 How to Run

1. Clone the repository.

```bash
git clone https://github.com/YOUR_USERNAME/AI-CV-Screening-System.git
```

2. Import `workflow.json` into n8n.

3. Configure your credentials:

- OpenAI
- Gmail OAuth2
- Google Sheets

4. Create a Google Form (or use the included workflow).

5. Execute the workflow.

6. Open Looker Studio Dashboard.

---

# 📈 Results

The system automatically provides:

- ✅ Candidate Evaluation
- ✅ Job Description Matching
- ✅ Candidate Ranking
- ✅ Hiring Recommendation
- ✅ Skills Gap Analysis
- ✅ Interview Questions
- ✅ Suitable Roles
- ✅ Automated Emails
- ✅ HR Dashboard

---

# 🔮 Future Improvements

- [ ] PostgreSQL integration
- [ ] Multi-user authentication
- [ ] HR Admin Portal
- [ ] Resume Ranking Algorithm
- [ ] AI Interview Assistant
- [ ] PDF Candidate Report
- [ ] Candidate History Tracking
- [ ] Multi-language Support

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

## Abdallah Alkilani

**AI Engineer | Machine Learning | Computer Vision | AI Automation**

- GitHub: https://github.com/abdallahkilani-ai
- LinkedIn: https://linkedin.com/in/abdallah-kilani-a18040377

---

⭐ If you found this project useful, consider giving it a star on GitHub.