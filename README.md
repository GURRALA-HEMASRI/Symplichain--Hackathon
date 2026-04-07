# Symplichain Hackathon Submission

## 👨‍💻 Candidate
Gurrala Hemasri  
GitHub: https://github.com/GURRALA-HEMASRI  

---

## 📌 Overview
This repository contains supporting materials for the Symplichain Software Engineering Intern Hackathon.

The main submission is a PDF document explaining:
- Request throttling system (rate limiting + fairness)
- Mobile app architecture
- CI/CD pipeline design
- Debugging strategy for production issues

---

## ⚙️ CI/CD Pipeline (Part 3)

This repo includes a sample GitHub Actions workflow:

📂 `.github/workflows/deploy.yml`

### Features:
- Trigger on `staging` and `main` branches
- Simulated deployment to EC2 (Gunicorn + Nginx)
- Static file upload to S3

---

## 🧠 Design Approach

- Practical solutions over over-engineering
- Reused existing stack (Django, Redis, Celery, AWS)
- Ensured fairness + strict rate limiting
- Focused on cost, scalability, and maintainability

---

## 📄 Submission

Final PDF submission contains full architecture and explanations.
