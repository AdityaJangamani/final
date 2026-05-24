verify and delete # Project Improvement Suggestions

## 🔴 Critical — Security Fixes

### 1. Plain-Text Passwords in Database
Your `add_employee.php` stores the raw password in a `plain_password` column:
```php
// Line 58: stores plain_password in DB
$stmt->execute([..., $plain_pw, ...]);
```
And `employees_dataset.sql` has all 50 passwords stored as plain text (`John@123`, etc.).

**Fix:** Remove the `plain_password` column entirely. If employees forget their password, use the forgot-password flow (which you already have!).

---

### 2. Admin Password Not Hashed in Schema
In `database/schema.sql` line 83:
```sql
INSERT INTO users (username, password, role) VALUES ('admin', 'admin123', 'admin')
```
But `index.php` uses `password_verify()` — so this plain-text password **won't even work** for login. The admin password needs to be a bcrypt hash.

**Fix:**
```sql
-- Generate this hash with: php -r "echo password_hash('admin123', PASSWORD_BCRYPT);"
INSERT INTO users (username, password, role) 
VALUES ('admin', '$2y$10$...hashed...', 'admin');
```

---

### 3. SMTP Credentials Exposed in Code
`php/email_config.php` has your real Gmail app password hardcoded:
```php
define('SMTP_PASSWORD', 'dkcnixfahpxsiwxs');  // ← Real credential!
```

**Fix:** Move to a `.env` file or config file outside the web root that's excluded from git.

---

### 4. No CSRF Protection on Forms
All your forms (`add_employee.php`, `add_salary.php`, `employee_login.php`, etc.) have **no CSRF tokens**. An attacker could craft a fake form on another site that submits to your endpoints.

**Fix:** Add a CSRF token to every form:
```php
// Generate: $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
// In form:  <input type="hidden" name="csrf_token" value="<?= $_SESSION['csrf_token'] ?>">
// Verify:   if ($_POST['csrf_token'] !== $_SESSION['csrf_token']) die('Invalid request');
```

---

## 🟡 Important — Code Quality

### 5. No `.gitignore` File
You're missing a `.gitignore`. Without it, sensitive files and large directories get committed.

**Add this `.gitignore`:**
```
.venv/
python/venv/
models/*.pkl
uploads/profile_pics/*
php/email_config.php
*.log
```

---

### 6. Duplicate Department Salary Defaults
The salary mapping is copy-pasted in **two files**:
- `add_employee.php` (lines 13-21)
- `import_employees.php` (lines 19-27)

**Fix:** Move to a shared config file like `php/config.php` and include it in both.

---

### 7. Hardcoded Inline Styles
Many pages (like `add_employee.php`, `dashboard.php`, `add_salary.php`) have inline styles:
```php
<div style="background: rgba(16,185,129,0.2); color: #34D399; padding: 1rem; ...">
```
These success/error message styles are repeated across almost every page.

**Fix:** Add CSS classes like `.alert-success` and `.alert-error` to `css/style.css` and use them everywhere.

---

### 8. `predictions` Table Is Never Used
Your `schema.sql` defines a `predictions` table and you even have `predictions_dataset.sql` with 50 rows of static data — but **no PHP page ever reads from or writes to this table**. All predictions come live from the Flask API.

**Options:**
- **Delete** the `predictions` table and `predictions_dataset.sql` if you don't need historical prediction storage
- **Or** add code to `prediction.php` to save each prediction result to this table for historical tracking (recommended — adds value to the project)

---

## 🟢 Nice to Have — Feature Improvements

### 9. Add Model Accuracy Display
Your `train_from_db.py` prints accuracy metrics to the console, but users never see them. You could save the metrics to the `training_data_log` table (which already exists!) and display them on the dashboard.

---

### 10. Add a Search Bar to View Employees
`view_employee.php` renders all employees in a table but has no **search or filter** functionality. Adding a JavaScript search/filter for name, department, or ID would be very useful.

---

### 11. Employee Dashboard — Show Prediction Results
Currently only admins can see AI predictions. Consider adding a read-only prediction summary to `employee_dashboard.php` so employees can see their own:
- Promotion readiness
- Productivity score
- Category (High Potential / Steady / Underperformer)

---

### 12. Add Data Validation to `employee_dataset_50.csv`
The `Attrition` column uses `"Yes"/"No"` strings, but `train_from_csv.py` generates attrition as `0/1`. If someone trains from this CSV, the model will fail or produce garbage results.

**Fix:** Change CSV values to `0`/`1`, or add conversion logic in `train_from_csv.py`.

---

### 13. Add `mysql-connector-python` to `requirements.txt`
`train_from_db.py` requires `mysql-connector-python` but it's **not listed** in `requirements.txt`. Anyone setting up from scratch will get an import error.

**Fix:** Add to `requirements.txt`:
```
mysql-connector-python==8.2.0
```

---

## Priority Summary

| Priority | Item | Effort |
|---|---|---|
| 🔴 Critical | Remove `plain_password` column | 30 min |
| 🔴 Critical | Hash admin password in schema | 5 min |
| 🔴 Critical | Move SMTP credentials to `.env` | 15 min |
| 🔴 Critical | Add CSRF tokens to all forms | 1 hour |
| 🟡 Important | Add `.gitignore` | 5 min |
| 🟡 Important | Extract shared config (dept salaries) | 15 min |
| 🟡 Important | Replace inline styles with CSS classes | 30 min |
| 🟡 Important | Use or remove `predictions` table | 15 min |
| 🟢 Nice | Display model accuracy on dashboard | 1 hour |
| 🟢 Nice | Add search to employee list | 30 min |
| 🟢 Nice | Fix CSV attrition format | 10 min |
| 🟢 Nice | Add mysql-connector to requirements.txt | 2 min |
