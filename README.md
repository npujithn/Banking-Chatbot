# Banking Support Chatbot

A Django-based banking support platform that provides a text chatbot for answering common banking FAQs, customer registration and login, chat interaction history, loan application submission, and an administrator interface for reviewing loan applications.

> **Project / academic prototype:** This repository contains an older Django application and demonstrates FAQ retrieval and basic banking-support workflows. It is not a production banking system. Do not enter real customer details, passwords, PAN, Aadhaar, account numbers, or financial information.

## Features

- Customer registration and login pages.
- Text-based banking FAQ chatbot.
- FAQ matching using TF-IDF representations and cosine similarity.
- Text preprocessing with NLTK (stop-word removal, stemming, and lemmatization).
- Machine-learning model comparison using K-Nearest Neighbors, Random Forest, and Support Vector Machine.
- Chat interaction storage in MySQL.
- Loan application submission and status tracking.
- Administrator pages for viewing users, chat records, and pending loan applications, and updating application status.

## Technology Stack

- **Language:** Python
- **Web framework:** Django
- **Database:** MySQL
- **Database connector:** PyMySQL
- **NLP:** NLTK
- **Data processing:** NumPy, Pandas
- **Machine learning:** Scikit-learn
- **Frontend:** HTML, CSS, Django templates

## Repository Structure

```text
IOMP-BankChatbot/
├── Chatbot/                 # Django project configuration and URL routing
├── ChatbotApp/              # Application views, templates, and static assets
│   ├── templates/
│   └── static/
├── Dataset/
│   └── BankFAQs.csv         # Banking FAQ dataset
├── model/
│   ├── question.npy
│   ├── answer.npy
│   └── Y.npy
├── database_schema.sql      # MySQL table definitions
├── manage.py
├── requirements.txt
├── .env.example             # Environment-variable template
└── README.md
```

## Prerequisites

The project uses legacy package versions. The original dependencies target an older Python environment; Python 3.7 is the closest intended runtime for these pinned versions. Compatibility with modern Python versions is not guaranteed.

You will need:

- Python 3.7
- MySQL Server
- pip

## Setup and Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

### 2. Create and activate a virtual environment

**Windows CMD:**

```bat
py -3.7 -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3.7 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure MySQL

Create the database and tables using the schema:

```bash
mysql -u root -p < database_schema.sql
```

The schema creates the `BankChatbot` database and the `register`, `interaction`, and `loan` tables.

### 5. Configure environment variables

Copy `.env.example` to `.env` as a reference, then set the values in your terminal or operating-system environment. The application reads environment variables directly; it does not automatically load the `.env` file.

**Windows CMD example:**

```bat
set DB_HOST=127.0.0.1
set DB_PORT=3306
set DB_NAME=BankChatbot
set DB_USER=root
set DB_PASSWORD=your_mysql_password
set DJANGO_SECRET_KEY=replace-with-a-long-random-secret
set DJANGO_DEBUG=True
set DJANGO_ALLOWED_HOSTS=127.0.0.1,localhost
set ADMIN_USERNAME=admin
set ADMIN_PASSWORD=choose-a-new-demo-password
```

Keep real credentials private. Never commit `.env` or paste passwords into source code.

### 6. Download required NLTK resources

Run Python and download the resources required by the text preprocessing code:

```bash
python
```

```python
import nltk
nltk.download('stopwords')
nltk.download('wordnet')
exit()
```

### 7. Run database migrations and start the server

```bash
python manage.py migrate
python manage.py runserver
```

Open the local development server:

```text
http://127.0.0.1:8000/
```

The included `run.bat` file can also start the Django development server after dependencies and database configuration are complete.

## Database Tables

- `register` — customer registration details.
- `interaction` — chatbot questions, answers, and interaction dates.
- `loan` — loan application details and application status.

## Important Security and Production Limitations

This codebase is an academic demonstration and should not be deployed as a real banking service without substantial security and engineering work. In particular:

- The existing application contains legacy authentication and database-query patterns that need a security review and replacement with Django authentication, password hashing, and parameterized ORM queries.
- Loan form fields include PAN and Aadhaar columns in the database schema. Do not use real identity data in this demo.
- Configure a strong secret key and administrator password through environment variables.
- Set `DJANGO_DEBUG=False`, configure `ALLOWED_HOSTS`, HTTPS, secure cookies, CSRF protections, access controls, logging, and database backups before any controlled deployment.
- The included FAQ retrieval and ML evaluation are educational functionality, not verified financial advice. The chatbot should not be used to make financial or lending decisions.

## Disclaimer

This project is intended for educational purposes and demonstration of a banking FAQ chatbot and basic banking-support workflows. It is not affiliated with or endorsed by any bank or financial institution.
