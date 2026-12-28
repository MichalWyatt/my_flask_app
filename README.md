# Flask Password Manager Site

This is a small website built with Flask, a web framework for Python. Visitors can register, log in, and change their password. New passwords are checked against rules based on the NIST password guidelines, and failed login attempts are saved to a log file.

## What I Built It With

- Python
- Flask
- HTML and CSS
- Built with help from Grok

## What You Need

- Python 3
- Flask, installed with pip (Python's package installer)

## How to Run It

Flask looks for web pages in a folder named `templates` and for CSS and images in a folder named `static`. In this repository those files are in the main folder, so move them first.

1. Download or clone this repository and open the folder in a terminal.
2. Create the two folders and move the files:

   **Windows (Command Prompt)**
   ```bat
   mkdir templates
   mkdir static
   move *.html templates
   move styles.css static
   move paving*.jp*g static
   ```

   **Mac or Linux**
   ```bash
   mkdir templates static
   mv *.html templates/
   mv styles.css paving*.jp*g static/
   ```

3. Install Flask:

   ```bash
   pip install flask
   ```

4. Start the website:

   ```bash
   python my_flask_app.py
   ```

5. Open http://127.0.0.1:5000/ in a browser.

## Pages

- `/register`: create an account
- `/login`: log in
- `/`: home page (you must be logged in)
- `/about`: about page for a sample paving company (you must be logged in)
- `/contact`: contact page (you must be logged in)
- `/update_password`: change your password (you must be logged in)
- `/logout`: log out

## Password Rules

A new password must:

- Be at least 12 characters long
- Have at least 1 uppercase letter
- Have at least 1 lowercase letter
- Have at least 1 number
- Have at least 1 special character
- Not be a common password

## Project Notes

- Failed login attempts are written to `failed_logins.log` with the time, the email entered, and the IP address.
- Accounts are kept in memory only, so new accounts and password changes are lost when the website stops.
- This is a class project for learning. It is not meant to be a real, secure password manager.
