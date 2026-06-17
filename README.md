# Campus Stay

A complete web-based Hostel Management System developed using Django, Python, SQLite (configurable for MySQL), HTML, CSS, JavaScript, and Bootstrap 5 following the Django MVT architecture.

## Features

### Admin Module
- Secure Admin Login
- **Dashboard**: View total students, available/occupied rooms, and pending complaints with interactive charts.
- **Student Management**: View registered students and their details.
- **Room Management**: Add rooms, manage capacity, availability, and pricing.
- **Room Allocation**: Allocate rooms to students tracking availability in real-time.
- **Complaint Management**: View student complaints and update their statuses.
- **Notice Board**: Post notices visible to all students.

### Student Module
- Secure Student Registration & Login
- **Dashboard**: View profile details, allocated room, and recent notices.
- **Profile Management**: Update personal and academic details.
- **Room Details**: View allocated room, capacity, and fees.
- **Complaints**: Submit new complaints and track their status.

## Technologies Used
- **Backend Framework:** Django 6.0 (Python 3.x)
- **Database:** SQLite (default for development), can be configured to MySQL
- **Frontend:** HTML5, CSS3, JavaScript, Bootstrap 5
- **Charts:** Chart.js

## Project Structure
```
Hostel Management System/
│
├── hostel_project/       # Main Django Project Directory
│   ├── settings.py       # App settings and database configuration
│   ├── urls.py           # Main URL routing
│   └── ...
│
├── hostel_app/           # Main Django App
│   ├── models.py         # Database schema
│   ├── views.py          # Core logic and views
│   ├── urls.py           # App URL routing
│   ├── forms.py          # Django forms
│   ├── templates/        # HTML templates using Bootstrap 5
│   └── ...
│
├── db.sqlite3            # Default database
├── manage.py             # Django management script
└── requirements.txt      # Project dependencies
```

## Database Schema (ER Outline)
- **User (Custom):** Extends AbstractUser with `is_student`, `is_admin`, `phone_number`.
- **StudentProfile:** `user` (1:1), `enrollment_number`, `course`, `date_of_birth`, `address`.
- **Room:** `room_number`, `capacity`, `vacancies`, `fee_per_month`.
- **RoomAllocation:** `student` (1:1), `room` (FK), `date_allocated`.
- **Payment:** `student` (FK), `amount`, `payment_date`, `month`, `status`, `receipt_number`.
- **Complaint:** `student` (FK), `title`, `description`, `status`, `date_submitted`.
- **Notice:** `title`, `content`, `date_posted`, `author` (FK to User).

## Installation & Setup Guide

### 1. Prerequisites
- Python 3.8+
- (Optional) MySQL Server for production

### 2. Setup Virtual Environment
```bash
python -m venv venv
# On Windows:
.\venv\Scripts\activate
# On Linux/Mac:
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Database Configuration (MySQL - Optional)
To use MySQL, ensure `mysqlclient` is installed and update `DATABASES` in `hostel_project/settings.py`:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'hostel_db',
        'USER': 'root',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

### 5. Run Migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Create Superuser (Admin)
```bash
python manage.py createsuperuser
```
*(When prompted, enter a username, email, and password. Log in to the Django admin panel and check the `is_admin` flag for this user for full app access)*

### 7. Run the Development Server
```bash
python manage.py runserver
```
Visit `http://127.0.0.1:8000/` in your browser.

## Sample Data included in SQLite
- **Admin user:** `admin` / `adminpass`
- Sample rooms and notices are pre-populated.
