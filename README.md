# 🎓 Quiz Events App - Setup Guide
---
## ✨ What This App Does

✅ Users can take quizzes with automatic scoring
✅ Admin can create quizzes with multiple question types
✅ View quiz history and performance analytics
✅ Manage events and user registrations
✅ Beautiful admin dashboard with statistics
✅ Fully responsive design (works on mobile, tablet, desktop)

---


Before you start, make sure you have these installed:

### Windows
- **Python 3.10+** → Download from https://www.python.org/downloads/
  - ⚠️ **IMPORTANT**: Check "Add Python to PATH" during installation


```


## 🚀 Installation (Step-by-Step)

### Step 1:Clone the Project
```bash
# Extract the ZIP file
# Open Command Prompt/Terminal in that folder
cd /path/to/quiz-events-app
```
---
### Step 2: Create Virtual Environment
python -m venv venv
.\venv\Scripts\Activate.ps1

If you get execution policy error:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
# Then run Activate.ps1 again
```
---

### Step 3: Install Dependencies
Make sure your virtual environment is activated.
```powershell
pip install --upgrade pip
pip install -r requirements.txt
```

#### macOS/Linux
```bash
pip3 install --upgrade pip
pip3 install -r requirements.txt
```

---

### Step 4: Create Database & Admin User

#### Windows
```powershell
py manage.py makemigrations
py manage.py migrate
py manage.py createsuperuser
```

**When prompted for `createsuperuser`, enter:**
- Username: `admin`
- Email: `admin@example.com`
- Password: `admin123` (or your own)

✅ **Remember these credentials - you'll use them to login to admin panel**

---

### Step 5: Load Sample Data (Optional but Recommended)

This loads 5 sample quizzes so you can test the app immediately.

#### Windows
```powershell
py manage.py populate_sample_data
```
You should see: `✅ Sample data created successfully!`

---

## 🎯 Configuration

### File: `config/settings.py`

Key settings you might want to change:

```python
# Line ~25: Debug Mode (set to False for production)
DEBUG = True  # Set to False when deploying

# Line ~27: Allowed Hosts (add your domain here for production)
ALLOWED_HOSTS = ['localhost', '127.0.0.1']

# Line ~40: Database (use PostgreSQL for production)
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}

# Line ~80: Email Configuration (optional)
EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'
```

---

## 🏃 Running the App

### Start the Development Server

#### Windows
```powershell
py manage.py runserver
```
You should see:
```
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.
```

✅ **Server is running!**

---

## 🌐 Accessing the App

Open your browser and visit these URLs:

| URL | Purpose | Who Can Access |
|-----|---------|-----------------|
| http://127.0.0.1:8000/ | Home page | Everyone |
| http://127.0.0.1:8000/quizzes/ | Browse quizzes | Everyone |
| http://127.0.0.1:8000/events/ | View events | Everyone |
| http://127.0.0.1:8000/admin/ | Admin panel | Admin only |
| http://127.0.0.1:8000/admin-dashboard/ | Analytics dashboard | Admin only |
| http://127.0.0.1:8000/users/login/ | User login | Everyone |
| http://127.0.0.1:8000/users/register/ | Create account | Everyone |

---

## 📖 Using the App

### For End Users

#### Register & Login
1. Visit http://127.0.0.1:8000/users/register/
2. Enter username, email, password
3. Click "Register"
4. You're automatically logged in!

#### Take a Quiz
1. Click "Quizzes" in navigation
2. Choose a quiz
3. Click "Start Quiz"
4. Answer all questions
5. Click "Submit Quiz"
6. See your score and results

#### View History
1. Click "History" in navigation (when logged in)
2. See all your quiz attempts
3. View scores and status (Passed/Failed)

### For Admin Users

#### Login to Admin Panel
1. Visit http://127.0.0.1:8000/admin/
2. Enter admin credentials (username: `admin`, password: `admin123`)
3. Click "Log in"

#### Create a Quiz
1. Click "Quizzes"
2. Click "Add Quiz"
3. Fill in:
   - **Title**: Quiz name
   - **Description**: What the quiz covers
   - **Difficulty**: Easy/Medium/Hard
   - **Passing score**: Percentage needed to pass (e.g., 70)
   - **Duration**: Minutes allowed (e.g., 15)
4. Click "Save"

#### Add Questions to Quiz
1. After creating quiz, click "Add Question"
2. Fill in:
   - **Question text**: The actual question
   - **Question type**: Multiple choice or True/False
3. Click "Save"
4. Add answers for the question
5. Mark one answer as "Correct"

#### View Dashboard Analytics
1. Visit http://127.0.0.1:8000/admin-dashboard/
2. See:
   - Total quizzes and questions
   - Quiz attempts and pass rate
   - Average score
   - Recent submissions
   - Quick action buttons

---

## 📁 Project Structure

```
quiz-events-app/
│
├── README.md                    ← This file
├── requirements.txt             ← Python dependencies
├── manage.py                    ← Django management
├── db.sqlite3                   ← Database (auto-created)
│
├── config/                      ← Project configuration
│   ├── settings.py              ← Settings
│   ├── urls.py                  ← Main URL routing
│   ├── wsgi.py
│   └── asgi.py
│
├── quiz/                        ← Quiz app
│   ├── models.py                ← Database models
│   ├── views.py                 ← Views/logic
│   ├── urls.py                  ← URL routes
│   ├── admin.py                 ← Admin config
│   ├── management/
│   │   └── commands/
│   │       └── populate_sample_data.py
│   ├── templates/quiz/          ← HTML templates
│   │   ├── home.html
│   │   ├── quiz_list.html
│   │   ├── quiz_attempt.html
│   │   ├── quiz_result.html
│   │   ├── quiz_history.html
│   │   └── admin_dashboard.html
│   └── migrations/
│
├── events/                      ← Events app
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│   ├── templates/events/
│   │   └── events.html
│   └── migrations/
│
├── users/                       ← Users app
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│   ├── templates/users/
│   │   ├── login.html
│   │   ├── register.html
│   │   └── dashboard.html
│   └── migrations/
│
├── templates/                   ← Global templates
│   └── base.html                ← Base template
│
├── static/                      ← Static files
│   ├── css/
│   └── js/
│
├── media/                       ← User uploaded files
│
└── venv/                        ← Virtual environment (auto-created)
```

---

## 🐛 Troubleshooting

### Problem: "Python not recognized"

**Solution:**
- Windows: Uninstall Python, reinstall and ✅ check "Add Python to PATH"
- macOS/Linux: Use `python3` instead of `python`

```bash
python3 --version
python3 -m venv venv
```

---

### Problem: "ModuleNotFoundError: No module named 'django'"

**Solution:** Make sure virtual environment is activated

```bash
# Windows - you should see (venv) in prompt
.\venv\Scripts\Activate.ps1


```

Then install dependencies:
```bash
pip install -r requirements.txt
```

---

### Problem: "Port 8000 already in use"

**Solution:** Use a different port

```bash
# Windows
py manage.py runserver 8001

```

Then visit: http://127.0.0.1:8001/

---

### Problem: "TemplateDoesNotExist"

**Solution:** Make sure you're in the project root directory

```bash
# Should contain manage.py
ls manage.py

# If not found:
cd path/to/quiz-events-app
```

---

### Problem: "Database errors"

**Solution:** Reset the database

```bash
# Windows
py manage.py migrate --run-syncdb
py manage.py createsuperuser


---

### Problem: "Static files not loading (CSS looks broken)"

**Solution:** Collect static files

```bash
# Windows
py manage.py collectstatic
---
```bash
# Activate virtual environment
# Windows
.\venv\Scripts\Activate.ps1
# macOS/Linux
source venv/bin/activate

# Create database migrations
py manage.py makemigrations

# Apply migrations to database
py manage.py migrate

# Create admin user
py manage.py createsuperuser

# Run development server
py manage.py runserver

# Load sample data
py manage.py populate_sample_data

# Collect static files (production)
py manage.py collectstatic

# Open Django shell
py manage.py shell

# Create new Django app
py manage.py startapp myapp

# Run tests
py manage.py test

# Deactivate virtual environment
deactivate
```
---
## 🎉 Success!

If all checks passed, congratulations! Your Quiz Events App is ready to use!

**Next Steps:**
1. Create new quizzes via admin panel
2. Add questions and answers
3. Test taking quizzes as a user
4. Customize the app for your needs
5. Deploy to production

---

## 📄 Version Info

- **Django**: 5.2.8 (LTS)
- **Python**: 3.10+
- **Last Updated**: November 2025
- **Status**: Production Ready

---

## 📋 Requirements File (`requirements.txt`)

```
Django==5.2.8
djangorestframework==3.16.1
python-decouple==3.8
Pillow==10.1.0
gunicorn==21.2.0
```

---
**👋 Good luck! Reach out if you need help!**

**Made with ❤️ using Django, Tailwind CSS, and Alpine.js**
