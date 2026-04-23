# StudentVault 🛡️

A sleek, small-scale student credential management system built with Python, Flask, and SQLite. This application features a premium glassmorphic UI and secure password handling.

## ✨ Features

- **Modern UI**: Beautiful dark-mode design with glassmorphism effects and smooth transitions.
- **Secure Authentication**: Password hashing using SHA-256 (via Werkzeug) to ensure user data protection.
- **Responsive Design**: Works seamlessly on mobile and desktop devices.
- **SQLite Backend**: Lightweight, file-based SQL database for easy deployment.
- **Session Management**: Persistent sessions for logged-in users.

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- Flask (`pip install flask`)

### Installation & Run

1. **Clone the repository**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/StudentVault.git
   cd StudentVault
   ```

2. **Initialize the Database**:
   ```bash
   python init_db.py
   ```

3. **Start the Application**:
   ```bash
   python app.py
   ```

4. **Access the App**:
   Open `http://127.0.0.1:5000` in your browser.

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3 (Vanilla), JavaScript
- **Backend**: Python (Flask)
- **Database**: SQL (SQLite)
- **Security**: Werkzeug Security Helpers

## 📁 Project Structure

```text
StudentVault/
├── static/
│   └── css/
│       └── style.css      # Custom glassmorphic styles
├── templates/
│   ├── index.html         # Login & Register UI
│   └── dashboard.html     # Secure landing page
├── app.py                 # Flask server & routes
├── database.db            # SQLite database file (generated)
├── init_db.py             # DB initialization script
└── README.md              # Documentation
```

## 🔒 Security Note

This app uses `werkzeug.security` for password hashing and salting. The secret key in `app.py` should be replaced with a secure random string for production environments.

---
Built with ❤️ for student security.
