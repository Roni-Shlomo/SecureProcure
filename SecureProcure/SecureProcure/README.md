# SecureProcure | Secura

A full-stack computer equipment procurement system developed as an academic cybersecurity project. It combines equipment ordering and administration with JWT authentication, role-based access control, HTTPS, audit logging, and machine-learning-based anomaly detection.

## Features

- User registration and login, bcrypt password hashing and JWT authentication.
- Role-based access control for administrators, employees and viewers.
- Equipment inventory, shopping cart, checkout and order history.
- Administrative user, equipment and order management.
- Local certificate issuance and application-level certificate signature validation.
- Audit logging and anomaly scoring using sentence embeddings and Isolation Forest.

## Machine learning

Audit log text is encoded using the Hugging Face `sentence-transformers/all-MiniLM-L6-v2` model. An Isolation Forest model scores unusual log entries. Administrators can train the detector and analyze logs through dedicated API endpoints.

## Technology stack

Python, FastAPI, SQLAlchemy, PostgreSQL, HTML, CSS, JavaScript, scikit-learn, Sentence Transformers, NumPy, Joblib and cryptography.

## Architecture

```text
Browser (HTML / JavaScript)
    | HTTPS REST API
FastAPI (authentication, RBAC, inventory, orders)
    |-- PostgreSQL (users, equipment, orders, logs)
    |-- Local certificate service
    `-- Anomaly detection (embeddings + Isolation Forest)
```

## Getting started

See [SETUP.md](SETUP.md) for local installation and execution instructions.

## Security scope

This is an educational group project, not a production-ready security system. Registration permits role selection for demonstration purposes. Certificates are passed in an application header; this is not mutual TLS or proof of private-key possession. Certificate lifecycle and authorization controls require further hardening before deployment. Use only locally with test data. The included model is a serialized academic artifact; only load trusted Joblib files.

## Contributors

Academic group project. Original contributors: Yarin Hai Ben David, Nikol Yosef, Roni Shlomo, Ana Tsitsiashvili, Sagi Dreshman.
