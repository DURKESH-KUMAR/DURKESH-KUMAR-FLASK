# Flask CRUD App

> A Flask web app for adding, editing and deleting users in a MySQL database.

## Features

- List all users
- Add, edit and delete a user
- HTML templates rendered with Jinja

## Files

- `flask/app.py` - main application and routes
- `flask/new.py` - minimal version that only lists users
- `flask/templates/` - home, add-user and edit-user pages
- `flask/others/` - alternative version with its own templates and stylesheet
- `flask/crud.db` - database file from the exercise

## Routes

| Route | Purpose |
| --- | --- |
| `/` | List users |
| `/addusers.html` | Add a user |
| `/edituser/<id>` | Edit a user |
| `/deleteuser/<id>` | Delete a user |

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/DURKESH-KUMAR-FLASK.git
cd DURKESH-KUMAR-FLASK
```

1. Install the dependencies:
   ```bash
   pip install flask flask-mysqldb mysql-connector-python
   ```
2. In MySQL, create a database named `crud` with a `users` table. The columns it needs are in the queries in `flask/app.py`.
3. Set your own MySQL user and password in `flask/app.py`.
4. Run the app:
   ```bash
   cd flask
   python app.py
   ```

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
