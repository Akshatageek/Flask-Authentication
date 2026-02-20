# Flask Auth App

A Flask-based authentication application with user registration and login functionality.

## Features

- User Registration with validation:
  - Name validation (required)
  - Email validation (required and unique)
  - Password validation (required, minimum 6 characters)
- Secure password hashing using bcrypt
- User Login with email and password
- Dashboard for authenticated users
- Logout functionality

## Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd Flask_Auth
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Running the Application

1. Activate the virtual environment (Windows):
```bash
activate.bat
```

2. Run the Flask app:
```bash
python app.py
```

3. Open your browser and go to `http://localhost:5000`

## Project Structure

```
Flask_Auth/
├── app.py              # Main Flask application
├── requirements.txt    # Project dependencies
├── templates/          # HTML templates
│   ├── base.html      # Base template
│   ├── index.html     # Home page
│   ├── register.html  # Registration form
│   ├── login.html     # Login form
│   └── dashboard.html # User dashboard
└── instance/          # Instance folder (database)
```

## Database

The application uses SQLite database. The database file is created automatically in the `instance/` folder.

## Validation Rules

### Registration Form:
- **Name**: Must not be empty
- **Email**: Must not be empty and must be unique
- **Password**: Must not be empty and at least 6 characters long

## Deployment

This application is deployed on Render.

## Technologies Used

- Flask
- Flask-SQLAlchemy
- bcrypt
- SQLite
