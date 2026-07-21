<div align="center">

# SACE - School Alert & School Coexistence System

### Streamlining school incident management through real-time alerts and centralized case tracking.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

</div>

---

# About the Project

**SACE (School Alert & School Coexistence System)** is a web application developed as a final degree project for the **Analista Programador** program at **INACAP**, in collaboration with **Colegio Villa San Miguel**.

The project addresses a real-world challenge faced by educational institutions: managing classroom incidents efficiently while ensuring proper communication, traceability and documentation throughout the entire process.

Teachers can submit alerts in real time from the classroom, allowing the School Coexistence Team to receive, assign, manage and close each case through a centralized platform.

---

# Problem Statement

Many schools still rely on informal communication channels or manual processes to report classroom incidents.

This often leads to:

- Delayed response times.
- Lack of case traceability.
- Inconsistent documentation.
- Difficult follow-up.
- Limited reporting capabilities.

SACE was designed to digitalize this workflow through a centralized management platform.

---

# Main Features

- Real-time classroom alert generation.
- Incident management dashboard.
- Case assignment to responsible staff.
- User authentication and role management.
- Digital incident history.
- Case status tracking.
- Automatic documentation generation.
- Administrative dashboard.
- School coexistence record management.

---

# My Contribution

This project was developed by a three-member team.

My primary responsibilities included:

- Database design.
- Backend development using Django.
- Business logic implementation.
- Database modeling.
- Technical documentation.

Frontend development was implemented by another team member.

---

# Technologies

| Category | Technologies |
|----------|--------------|
| Backend | Python, Django |
| Database | PostgreSQL, SQLite |
| Frontend | HTML5, CSS3, Bootstrap |
| Version Control | Git, GitHub |

---

# System Architecture

```
Teacher
     │
     ▼
Create Alert
     │
     ▼
Django Backend
     │
     ▼
Database
     │
     ├──────────────► School Coexistence Team
     │                     │
     │                     ▼
     │              Case Management
     │                     │
     ▼                     ▼
Administrative Dashboard
     │
     ▼
Incident History
```

---

# Project Goals

- Improve response times for school incidents.
- Centralize incident management.
- Provide complete traceability.
- Reduce manual administrative work.
- Improve communication among staff members.
- Generate reliable digital records.

---

# What I Learned

During this project I strengthened my skills in:

- Database design.
- Relational database modeling.
- Django backend development.
- Authentication and authorization.
- Business logic implementation.
- Team collaboration.
- Technical documentation.
- Software development lifecycle.

---

# Future Improvements

Possible future enhancements include:

- REST API integration.
- Email notifications.
- Push notifications.
- Docker containerization.
- Automated testing.
- Dashboard analytics.
- Mobile application.
- Cloud deployment.

---

# Screenshots

> Screenshots will be added soon.

---

# Installation

```bash
git clone https://github.com/SofiGon/sace-school-alert-system.git

cd sace-school-alert-system
```

Create a virtual environment.

```bash
python -m venv venv
```

Activate the environment.

```bash
venv\Scripts\activate
```

Install dependencies.

```bash
pip install -r requirements.txt
```

Run the project.

```bash
python manage.py runserver
```

---

# Project Status

🚧 Academic project completed.

Currently being documented and improved as part of my professional portfolio.

---

# License

This repository is licensed under the MIT License.

---

# Contact

**Sofía Góngora**

LinkedIn

https://www.linkedin.com/in/sofigonat/

GitHub

https://github.com/SofiGon
