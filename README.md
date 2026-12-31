# Secure Coding Review – Django Task Manager

**CodeAlpha Cybersecurity Internship – Task 3**

## Project Overview

This project performs a secure coding review of a Python Django Task Manager application. The objective is to identify potential security weaknesses, review existing security controls, and recommend improvements.

## Technologies Used

- Python
- Django 5.2.20
- Django REST Framework
- SQLite
- Git and GitHub

## Security Areas Reviewed

- Authentication and authorization
- User-specific task access
- Cross-user API access protection
- CSRF protection
- Password validation
- Environment variable and secret-key management
- Production security settings
- Input validation

## Security Improvements and Testing

The review includes:

- API authorization tests preventing users from modifying or deleting another user's tasks.
- User-specific task filtering.
- Environment-file protection through `.gitignore`.
- Review of Django production security settings.
- Review of authentication and API configuration.

## Security Audit Report

See **[SECURITY_AUDIT.md](SECURITY_AUDIT.md)** for the review scope, observations, recommendations, and test results.

## Run the Project Locally

Clone the repository:

```bash
git clone https://github.com/shrivardhankate/CodeAlpha_SecureCodingReview.git
cd CodeAlpha_SecureCodingReview
```

Create and activate a virtual environment, then install dependencies:

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Configure the required environment variables using a private `.env` file. Refer to `.env.example` for the expected configuration.

Run migrations:

```bash
python manage.py migrate
```

Start the development server:

```bash
python manage.py runserver
```

## Run Security Tests

Execute:

```bash
python manage.py test tasks
```

**Test result:** 12 tests passed in the reviewed local test run.

## Project Structure

```text
CodeAlpha_SecureCodingReview/
├── config/
├── tasks/
├── SECURITY_AUDIT.md
├── manage.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Scope and Disclaimer

This project is an educational secure coding review conducted as part of the CodeAlpha Cybersecurity Internship.

The review is based on the application code and automated tests examined. It is not a full penetration test or a guarantee that the application is free from vulnerabilities.

## Author

**Shrivardhan Kate**

- GitHub: https://github.com/shrivardhankate
- LinkedIn: https://www.linkedin.com/in/shrivardhan-kate/
- Email: kateshrivardhan@gmail.com