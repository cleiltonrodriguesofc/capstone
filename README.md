# Portfolio Cleilton - CS50 Web Programming Capstone


This project is my final Capstone submission for CS50’s Web Programming with Python and JavaScript.

**It works as a "Portfolio Hub":** I have adapted and integrated multiple professional web systems I engineered—which normally require private access—into this single, public demonstration platform. This allows me to showcase my Full-Stack skills and System Design architecture without compromising the security or access controls of the live commercial versions.

## Distinctiveness and Complexity

This project satisfies the distinctiveness and complexity requirements by integrating three distinct, real-world business applications into a single cohesive Django architecture. Unlike the course's social network or e-commerce projects, this portfolio focuses on **Business Process Automation (BPA)** and **Data Engineering**.

### Why it is Distinct
*   **Not a Social Network or E-commerce**: This project does not follow the user-to-user interaction patterns of Project 4 (Network) or the listing-bid patterns of Project 2 (Commerce). Instead, it solves specific productivity and industrial problems.
*   **Hardware Integration**: The `prograos` app includes logic (in `scale_integration.py` and `scale_views.py`) to interface with physical industrial scales via serial ports/network streams to capture grain weights automatically **(Note: This module is currently being built and tested)**, a feature completely unique from any course material.
*   **PDF Parsing & Generation**:
    *   `brokerage_analyzer` uses `pdfminer` and `correpy` to parse complex unstructured PDF financial statements (brokerage notes), extracting tables and calculating tax obligations.
    *   `prograos` generates digital receipts and invoices (`nfe_builder.py`) using `reportlab` and signs them digitally with A1 certificates (`certificate.py`). **(Note: NF-e generation is currently under active development)**.
*   **Multi-Tenancy**: The `reforco` app implements a SaaS-style multi-tenant architecture where teachers manage independent student cohorts, attendance, and billing.

### Why it is Complex
The codebase complexity significantly exceeds the standard projects:
1.  **Backend Logic**:
    *   **Custom Signal Handling**: Extensive use of Django signals to trigger automated actions (e.g., generating an invoice when a weight ticket is closed).
    *   **Asynchronous Tasks**: Financial data processing and email dispatching are handled to prevent blocking the main thread.
    *   **Dynamic Reporting**: `prograos/reports.py` contains complex aggregation logic to generate daily, weekly, and monthly yield reports for agricultural warehouses.
2.  **Frontend Interactivity**:
    *   The project uses raw JavaScript (no heavy frontend frameworks essentially, maintaining the spirit of the course) for dynamic interfaces.
    *   `prograos` features a real-time dashboard that polls backend endpoints to show live scale readings and truck queue status.
    *   `brokerage_analyzer` features an interactive file upload and processing status interface.
3.  **Security & Architecture**:
    *   Implements **Clean Architecture** principles across apps.
    *   Production-ready settings with `django-decouple` for environment variables, `whitenoise` for static files, and security headers (HSTS, SSL Redirect).
### 🎓 Academic Projects (CS50W)
Projects developed for Harvard's CS50 Web Programming certification.
(Note: These projects were developed during the course but are not included in this Capstone submission to adhere to distinctiveness requirements.)

## 🧪 Quality Assurance
- **CI/CD:** GitHub Actions pipeline runs tests and linting.
- **Testing:** Comprehensive unit tests for business logic (e.g., tax calculations).
- **Code Quality:** PEP8 enforcement via Flake8.

## 📁 Project Structure

```
portfolio_cleilton/                         # Main project folder
├── core/                                   # Portfolio Framework (Home, About, Layout)
├── brokerage_analyzer/                     # Investment Tax Calculator
├── contact/                                # Contact Form Handler
├── prograos/                               # Grain Management System
├── reforco/                                # Student Management SaaS
├── portfolio_cleilton/                     # Project Settings
├── manage.py
├── db.sqlite3
└── README.md
```

## � File Contents

The following list describes the most critical files in the project, as required for the CS50W distinctiveness verification:

### 🌾 ProGrãos (Grain Management)
*   **`prograos/views/finance.py`**: Handles the complex logic for issuing invoices (`NotaCarregamento`), registering payments, and calculating profit margins per shipment.
*   **`prograos/services/weighing_service.py`**: Business logic service that interacts with the weighing hardware interface to calculate net weights and sack quantities. *(Under Construction)*
*   **`prograos/nfe_builder.py`**: A specialized module that generates official Brazilian Electronic Invoices (NF-e) in XML format. It constructs the XML tree structure required by the government API. *(Under Construction)*
*   **`prograos/certificate.py`**: Manages the loading and cryptographic signing of A1 digital certificates used to sign PDF receipts and XML invoices.
*   **`prograos/models.py`**: Contains the complex data models including `PesagemCaminhao` (Truck Weighing), `Amostra` (Grain Sample - *Feature currently paused*), and `RegistroFinanceiro` (Financial Record).

### 📈 Brokerage Analyzer (Finpy)
*   **`brokerage_analyzer/src/use_cases/data_aggregator.py`**: The core engine of this app. It uses regex and PDF parsing to scan brokerage notes, identify asset types (Stocks, FIIs, ETFs), and aggregate transactions by day to calculate average price.
*   **`brokerage_analyzer/src/infrastructure/pdf_parser.py`**: Handles the low-level extraction of raw text from PDF files using `pdfminer.six`.
*   **`brokerage_analyzer/views.py`**: Manages the upload of PDF files, processes them asynchronously, and serves the Excel report download.
*   **`brokerage_analyzer/models.py`**: Defines the `Transaction` model which stores normalized trading data.

### 📚 Reforço Escolar (SaaS)
*   **`reforco/views.py`**: Contains all view logic for the student management system, including the attendance dashboard (`dashboard`) and payment reports (`relatorio_pagamentos`).
*   **`reforco/models.py`**: Defines the `Aluno` (Student) entity and its relationships with `Presenca` (Attendance) and `Pagamento` (Tuition).
*   **`reforco/forms.py`**: Handles the complex form validation for multi-student attendance taking (`PresencaMultiForm`).

### 🌐 Core & Portfolio
*   **`core/views.py`**: Handles the main portfolio navigation, rendering the "Project List" and "About Me" pages.
*   **`portfolio_cleilton/settings.py`**: Configuration file managing `INSTALLED_APPS`, database connections (SQLite for dev), and static file handling with `whitenoise`.

## �🛠️ Technologies Used

- **Backend**: Django 4.2 (LTS)
- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap 5
- **Database**: SQLite (development)
- **Styling**: Custom CSS with a professional blue palette
- **Icons**: Font Awesome
- **Responsiveness**: Bootstrap Grid System

## 🎨 Design

### Color Palette
- **Dark Blue**: #0A192F (main backgrounds)
- **Medium Blue**: #4A90E2 (highlight elements)
- **Light Blue**: #CCD6F6 (secondary text)
- **White**: #FFFFFF (card backgrounds)
- **Gray**: #8892B0 (supporting text)

### Portfolio Sections
1. **Hero Section**: Professional introduction with photo and summary
2. **About Me**: Professional experience and career goals
3. **Technical Skills**: Technologies categorized for clarity
4. **Featured Projects**: Showcase of key projects
5. **Contact**: Form and social media links

## 🚀 How to Run

### Prerequisites
- Python 3.10+
- pip
- **Docker Desktop** (Required for containerized run)
- **Git**

### Installation
```bash
# Clone or download the project
cd portfolio_cleilton

# Create and activate a virtual environment (CRITICAL for running flake8/tests)
python -m venv venv
source venv/bin/activate  # On Windows Git Bash: source venv/Scripts/activate
                          # On Windows CMD: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py makemigrations
python manage.py migrate

# Start the server
python manage.py runserver
```

### Access
- **Portfolio**: http://localhost:8000
- **Admin**: http://localhost:8000/admin (create superuser with `python manage.py createsuperuser`)

### Security & Deployment Envs

For production deployment, ensure the following environment variables are set:

| Variable | Description | Example |
|----------|-------------|---------|
| `DEBUG` | **Must** be `False` in production | `False` |
| `SECRET_KEY` | Strong random string (50+ chars) | `django-insecure-...` |
| `RENDER_EXTERNAL_HOSTNAME` | Your app's public hostname | `myapp.onrender.com` |

**Security Note:**
When `DEBUG=False`, the application automatically enables:
- SSL Redirect (HTTPS enforcement)
- Secure Cookies (Session & CSRF)
- HSTS (HTTP Strict Transport Security)

## � Docker Support
The project is fully containerized for easy development and deployment.

### Run with Docker Compose
```bash
# Build and start services
docker compose up --build

# Run in background (detached)
docker compose up -d

# Stop services
docker compose down
```
The application will be available at `http://localhost:8000`.

## 🧪 Run Quality Checks
To ensure code quality before pushing, run the following commands:

### Linting (Flake8)
Check for PEP8 compliance:
```bash
flake8 .
```

### Automated Tests
Run the full test suite (60+ tests):
```bash
python manage.py test
```

## 🔄 CI/CD Pipeline (GitHub Actions)
This repository is configured with a **Continuous Integration** pipeline defined in `.github/workflows/ci.yml`.

**Triggers:**
- Push to `main` or `development` branches.
- Pull Requests to `main` or `development`.

**Jobs:**
1.  **Setup**: Installs Python (3.11 & 3.12) and dependencies.
2.  **Linting**: Runs `flake8` to enforce code style.
3.  **Testing**: Executes `python manage.py test` to verify business logic.

Status badges are visible in the repository header.

## �📝 Integrating Projects

### 1. Existing Django Projects
To integrate a project (e.g., a student management system):
```bash
# Copy project files to a new app
python manage.py startapp new_project
cp your_project/models.py new_project/models.py
cp your_project/views.py new_project/views.py
cp -r your_project/templates/* templates/new_project/
cp -r your_project/static/* static/new_project/

# Update URLs in new_project/urls.py
# Add to INSTALLED_APPS in settings.py
# Run migrations
python manage.py makemigrations new_project
python manage.py migrate
```

### 2. Frontend/React Projects
```bash
# Option A: Static build
npm run build
cp -r build/* static/new_project/

# Option B: Embed via iframe for live projects
# Add iframe in Django template
```

## 🔧 Customization

### Update Personal Information
Edit `core/views.py` to modify:
- Name and title
- Professional summary
- Social media links

### Add New Projects
1. Create a new Django app:
```bash
python manage.py startapp new_project
```
2. Add to `INSTALLED_APPS` in `settings.py`.
3. Configure URLs in `portfolio_cleilton/urls.py`.
4. Create views and templates.

### Modify Design
- **CSS**: Update `static/css/style.css`.
- **Colors**: Adjust CSS variables in `style.css`.
- **Layout**: Edit templates in `templates/`.

## 📱 Project URLs
- `/` → Homepage
- `/projects/` → Project list (All Projects)
- `/projetos/reforco/` → Reforço Escolar
- `/projetos/prograos/` → ProGrãos
- `/projetos/brokerage_analyzer/` → Brokerage Analyzer
- `/contact/` → Contact pages designed to be mobile-responsive from the ground up, using Bootstrap 5 grid and custom media queries.
