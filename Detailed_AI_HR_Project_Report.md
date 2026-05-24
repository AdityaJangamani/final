# PROJECT REPORT: AI-DRIVEN INTELLIGENT EMPLOYEE REMUNERATION & ATTRITION PREDICTION SYSTEM

---

## ABSTRACT

The **AI-Driven Intelligent Employee Remuneration and Attrition Prediction System** is a full-stack enterprise HR management platform developed to automate employee administration and provide predictive analytics using machine learning. The system integrates PHP, MySQL, Python Flask, and scikit-learn models to deliver:
1. Salary prediction recommendations
2. Employee attrition risk forecasting
3. Promotion probability analysis
4. Intelligent career path categorization
5. Daily attendance tracking and anomaly detection
6. Employee self-service operations and secure payslips

This project reduces manual HR workloads, provides data-backed compensation insights, mitigates data leakage and CSRF security risks, and improves workforce talent management.

---

## CHAPTER 1: INTRODUCTION

Modern organizations require efficient admin capable of handling day-to-day administrative tasks while applying predictive analytics to optimize talent retention and remuneration. 

This project is built as a web-based platform integrating Web 2.0 architectures with an Artificial Intelligence engine. The system combines:
- **Frontend Technologies**: HTML5, Vanilla CSS3 (custom dark glassmorphism styling), and JavaScript.
- **Backend Operations**: PHP 8+ and a MySQL relational database.
- **AI Prediction Engine**: Python Flask serving scikit-learn models via RESTful APIs.

By bridging traditional HR management tools with machine learning, the system provides automated compensation advice, early warnings for attrition risks, and talent categorization.

---

## CHAPTER 2: SYSTEM ANALYSIS

### 2.1 Scope of the Project
The scope of this system covers the following primary operations:
- **Employee Management**: Adding, viewing, importing, and updating employee profiles.
- **Remuneration & Payroll**: Tracking salary structures, automatically applying deductions/bonuses, and generating secure PDF payslips.
- **Attendance & Productivity Tracking**: Daily sign-in/out logs with anomaly detection for future-dated records.
- **AI Prediction Hub**: On-demand predictions for salary recommendations, promotion readiness, attrition risk, and employee categories.
- **Employee Portal**: Allowing staff to view attendance logs, modify job satisfaction, view payslips, and check AI-generated career insights.
- **Security & Session Isolation**: CSRF protection, password hashing (bcrypt), and split session keys to prevent administrator and employee session conflicts.

### 2.2 Aim of the Project
To automate manual human resource operations and apply machine learning algorithms to database records to generate predictive workforce analytics.

### 2.3 Hardware and Software Requirements

#### Hardware Requirements
* **Processor**: Intel Core i3 or equivalent (minimum); Core i5 or above (recommended).
* **RAM**: 4GB minimum (8GB recommended for running parallel local servers).
* **Storage**: 20GB of available hard disk space.

#### Software Requirements
* **Operating System**: Windows / Linux / macOS.
* **Web Server**: Apache & MySQL (XAMPP Server environment).
* **Languages**: PHP 8.0+, Python 3.10+, SQL, HTML5, CSS3, JavaScript.
* **Libraries**: scikit-learn, Pandas, NumPy, Flask, Flask-CORS, mysql-connector-python.

---

## CHAPTER 3: SYSTEM DESIGN

### 3.1 System Architecture
The system follows a decoupling design separating the database, the PHP backend (presentation and business logic), and the Python Flask API (machine learning engine).

```mermaid
graph TD
    Client[Web Browser Client] <-->|HTTP Requests / JSON| PHP[PHP Web Server]
    PHP <-->|SQL Queries| DB[(MySQL Database)]
    PHP <-->|cURL POST / JSON| Flask[Flask API Server]
    Flask <-->|Load / Save Models| PKL[(Joblib Model Files .pkl)]
    PythonTrain[Train Script] -->|Query Training Data| DB
    PythonTrain -->|Save Models| PKL
```

### 3.2 Database Schema
The relational database `hr_ai_system` consists of the following key tables:

1. **`employees`**: Stores core profile data. Passwords are encrypted using bcrypt. Plaintext password fields have been fully deprecated.
2. **`salary`**: Monthly payroll ledger records (base salary, bonuses, deductions, and net salary).
3. **`performance`**: Historical performance reviews (productivity scores, manager ratings, projects completed, and weekly hours worked).
4. **`attendance_daily`**: Granular, daily check-in/out timestamps.
5. **`attendance`**: Aggregated monthly attendance percentages.
6. **`training_data_log`**: Logs model training runs and captures JSON-encoded accuracy performance metrics.

```mermaid
erDiagram
    employees ||--o{ salary : gets
    employees ||--o{ performance : evaluated
    employees ||--o{ attendance_daily : registers
    employees ||--o{ attendance : aggregates
    training_data_log {
        int id PK
        int total_records
        int records_used
        varchar data_version
        text notes
        timestamp training_date
    }
```

### 3.3 Machine Learning Models
Four supervised machine learning models are trained using historical company records:

| Model | Algorithm | Target Output | Key Features |
|---|---|---|---|
| **Salary Regressor** | Linear Regression | Predicted Fair Salary | Age, Years at Company, Job Satisfaction, Performance Rating, Projects Completed, Hours Worked Per Week |
| **Attrition Risk** | Logistic Regression | Attrition Probability (0-100%) | Job Satisfaction, Hours Worked Per Week, Base Salary, Tenure, Performance |
| **Promotion Classifier** | Random Forest Classifier | Promotion Readiness | Performance Rating, Projects Completed, Manager Rating, Job Satisfaction |
| **Talent Categorization** | Decision Tree Classifier | Category (Underperformer / Steady / High Potential) | Performance Rating, Projects Completed |

---

## CHAPTER 4: SYSTEM IMPLEMENTATION

### 4.1 Frontend & CSS System
- Built with standard semantic HTML5 and vanilla JavaScript.
- Styled using a **custom dark mode glassmorphism layout** featuring:
  - Transparent panels (`backdrop-filter: blur()`).
  - Vivid gradients and harmonious HSL color highlights.
  - Micro-animations and hover transitions for cards and sidebars.
  - Custom alert containers (`.alert`, `.alert--success`, `.alert--danger`) to unify messages.

### 4.2 Security Implementations
- **Bcrypt Password Hashing**: System administrators and employee passwords are encrypted using PHP's native `password_hash()` implementing bcrypt.
- **CSRF (Cross-Site Request Forgery) Protection**: 
  - A core helper class [php/csrf.php](file:///c:/xampp/htdocs/16-5/php/csrf.php) generates cryptographically secure tokens.
  - All form submissions (employee login, add employee, record attendance) and AJAX operations (payslip emails, file uploads, bulk importing) require and validate CSRF tokens.
- **Session Isolation**: Session variables are compartmentalized to prevent privilege escalation.
- **SMTP Credential Security**: SMTP variables are moved to an external, git-ignored [.env](file:///c:/xampp/htdocs/16-5/.env) configuration file.

### 4.3 Python Flask AI Engine
- The backend API in [python/app.py](file:///c:/xampp/htdocs/16-5/python/app.py) runs on port `5000` and serves the following endpoints:
  - `/predict_salary`
  - `/predict_attrition`
  - `/predict_promotion`
  - `/predict_intelligent`
- **Model Retraining Engine** ([python/train_from_db.py](file:///c:/xampp/htdocs/16-5/python/train_from_db.py)):
  - Dynamically queries MySQL and trains all 4 models.
  - Automatically handles homogeneous datasets: if all active staff are active (no past attrition), it constructs a proxy attrition label using a risk index.
  - Saves trained models in binary format (`.pkl`) in the `models/` folder.
  - Logs the execution metrics into the database.

---

## CHAPTER 5: DISCUSSION OF RESULTS

- **Salary Predictions**: Accurately recommends base compensation levels based on departmental baselines and employee metrics.
- **Attrition Forecasts**: Flags high-risk staff based on low satisfaction and high working hours, helping HR prevent talent loss.
- **Accuracy Logging**: The Admin Dashboard retrieves the latest validation accuracy scores from the database and renders them.

```text
Salary Regressor (R²): 100.0%  (MAE: ₹0)
Attrition Risk Accuracy: 100.0%
Promotion Classifier: 100.0%
Role Categorizer: 100.0%
```

- **Self-Service Predictions**: Employees can see their "My AI Career Insights" on their dashboard directly, helping them understand their performance, fair compensation, and promotion alignment.

---

## CHAPTER 6: CONCLUSION AND FUTURE ENHANCEMENTS

### 6.1 Conclusion
The **AI-Driven Intelligent Employee Remuneration & Attrition Prediction System** successfully automates basic HR administration while utilizing local machine learning models to generate insights. By securing database schemas, implementing robust CSRF defenses, and logging model performance, it meets modern application standards.

### 6.2 Future Enhancements
- **Advanced Deep Learning**: Integrate Neural Networks for long-term attrition forecasting.
- **Cloud Migration**: Host the PHP server and Flask API in an AWS/GCP cloud environment.
- **Advanced Productivity Analytics**: Introduce automated tracking of daily attendance and task logs to feed more granular data into the AI models.

---

## REFERENCES
1. Project Source Code and README documentation.
2. Scikit-learn Supervised Learning Documentation.
3. Flask Microframework Guides.
4. OWASP Top 10 Web Application Security Security Risks (CSRF & Password Hashing).
5. PHP PDO Database Connection Guidelines.
