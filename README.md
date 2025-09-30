# Flask Portfolio Website

##  Overview
This is a personal portfolio website built using **Flask, HTML, and CSS**. It includes pages for Home, About, Projects, and Contact, making it a simple real-world mini web app.

##  Features
- Home page with an introduction
- About page with personal details and skills
- Projects page showcasing work
- Contact page with a form (name, email, message)
- Flash messages for form validation
- Custom CSS styling
- Optional favicon support

##  Project Structure
```
flask_portfolio/
├── app.py
├── templates/
│   ├── index.html
│   ├── about.html
│   ├── projects.html
│   └── contact.html
└── static/
    ├── style.css
    └── favicon.ico (optional)
```

##  Installation & Setup
1. Clone this repository or download the project.
2. Navigate into the project folder:
   ```bash
   cd flask_portfolio
   ```
3. Install Flask:
   ```bash
   pip install flask
   ```
4. Run the app:
   ```bash
   python app.py
   ```
5. Open your browser and go to:
   ```
   http://127.0.0.1:5000/
   ```

##  Notes
- The contact form currently shows success messages but does not send emails. You can extend it to save data or send email.
- To remove the `favicon.ico` 404 warning, add a favicon file in the `static/` folder and link it in `<head>`.
- Use a WSGI server like Gunicorn for production deployment.

##  Outcome
A working **portfolio website** built with Flask, ready to customize with your own details and projects.
