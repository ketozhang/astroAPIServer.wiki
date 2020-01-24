Let's get started. To get a taste on how to use astroAPIServer, let's create a simple API server that retrieves some data from our database.

## Creating the Flask App
Here's a boilerplate to create a Flask app that is extended by the astroAPIServer.API module. Let's begin by creating the file `app.py` to the your project directory.

```py
# /path/to/project/app.py
from pathlib import Path
from astroapiserver import API
from flask import Flask, jsonify, render_template, request

PROJECT_PATH = Path(__file__).parent.resolve()
DATA_PATH = PROJECT_PATH / "data"


app = Flask(__name__)
api = API(app, get_database=None)

@app.route("/data")
def get_data():
    return jsonify({'data': 42})
```
> **Note:** `pathlib.Path`, `PROJECT_PATH`, and `DATA_PATH` are optional.

Let's host the Flask server.

```sh
FLASK_ENV=development flask run
```

Not surprisingly the URL `localhost:5000/data` (or `/data` for short) returns our data.

## Configuring the Database
Most of you may already have a database with some data and are here looking for an API solution. If you don't, that's okay because you get to create your own toy database and choose whichever database management system (DBMS) you want.

> **Important:** astroAPIServer does not attempt to replace any Python database packages. It is up to you to choose which Python package you'd like to handle your database queries. However we do require the database package of your choice have to have an [DBAPI 2.0](https://www.python.org/dev/peps/pep-0249/) interface (if you don't what this is, don't worry; any popular database package likely follows this convention; e.g., [sqlite3](https://docs.python.org/3/library/sqlite3.html), [psycopg](http://initd.org/psycopg/), [pymysql](https://github.com/PyMySQL/PyMySQL), etc). If you haven't chosen your DBMS, I recommend getting started with [SQLite](https://www.sqlite.org/index.html) because its the easiest to install and the DBAPI 2.0 interface package sqlite3 is natively installed in Python.

From hereon, we'll use SQLite as our DBMS and sqlite3 as our database interface package. The instructions are nearly identical for any other database interface package.

Recall the boilerplate above has a placeholder line, `get_database=None`. Here is where you'll add your database. `get_database` expects a function that returns a database cursor object.

```py
# /path/to/project/app.py
import os
import sqlite3
from pathlib import Path
from astroapiserver import API
from flask import Flask, jsonify

PROJECT_PATH = Path(__file__).parents[1].resolve()
DATA_PATH = PROJECT_PATH / 'data'

def get_database(database):
    db_path = DATA_PATH / f'{database}.db'
    con = sqlite3.connect(db_path)
    cursor = con.cursor()
    return cursor

app = Flask(__name__)
api = API(app, get_database=get_database)

@app.route("/data")
def get_data():
    return jsonify({'data': 42})
```

I'll be creating a test database located in `/path/to/project/data/test.db`. In conventional DBMS, a database is not a file but it lives inside your DBMS environment. Depending on your DBMS, your `get_database` will be worded differently. Everything boils down to creating the DBMS connection object and getting a cursor object pointed to the database queried from the `get_database` required argument.

For example purposes, I have created a table `test.planets` using the following SQL query:

```sql
CREATE TABLE IF NOT EXIST planets (name text primary key, distance DECIMAL(10, 5));

INSERT INTO planets VALUES
    ("Mercury", 0.39),
    ("Venus", 0.72),
    ("Earth", 1.00),
    ("Mars", 1.52),
    ("Jupiter", 5.20),
    ("Saturn", 9.58),
    ("Uranus", 19.20),
    ("Neptune", 30.05);
```

Now let's get all of `test.planets` data using an API call on a new endpoint `/planets` returned to the web as a JSON response.

```py
# /path/to/project/app.py
# ...
@app.route("/planets")
def get_planets():
    database = "test"
    query = "SELECT * from planets;"
    return api.execute_query(database, query)
```

The URL `/planets` should return all planets with the following JSON data:

```json
{
	"data": [
		["Mercury", 0.39],
		["Venus", 0.72],
		["Earth", 1],
		["Mars", 1.52],
		["Jupiter", 5.2],
		["Saturn", 9.58],
		["Uranus", 19.2],
		["Neptune", 30.05],
	],
	"query": "SELECT * from planets;",
}
```

Now, you may wonder why this looks weird and where are all the field names. You may want the following instead:

```json
{
    "data": [
        {"distance": 0.39, "name": "Mercury"},
        {"distance": 0.72, "name": "Venus"},
        {"distance": 1, "name": "Earth"},
        {"distance": 1.52, "name": "Mars"},
        {"distance": 5.2, "name": "Jupiter"},
        {"distance": 9.58, "name": "Saturn"},
        {"distance": 19.2, "name": "Uranus"},
        {"distance": 30.05, "name": "Neptune"},
    ],
    "query": "SELECT * from planets;",
}
```

By default, cursors all if not many database interface packages return a list of values instead of a dictionary for each row. If you like a database table to be presented as a list of dictionaries you need a row factory.

For sqlite3 replace `cursor.row_factory` in `get_database`,

```py
##################
# DATABASE HANDLER
##################
def get_database(database):
    db_path = DATA_PATH / f"{database}.db"
    con = sqlite3.connect(db_path)

    def dict_factory(cursor, row):
        d = {}
        for idx, col in enumerate(cursor.description):
            d[col[0]] = row[idx]
        return d

    cursor = con.cursor()
    cursor.row_factory = dict_factory
    return cursor
```

> **Note:** This varies a lot between DBMS interfaces. A good keyword to search is dict cursors.

## SQL Query

Now you have the API endpoint `/planets` that essentially makes the simple SQL query `SELECT * FROM planets;`. We'd like to make more complex queries than that.

### Using Global Query Parameters

First, the good news. You do not have to create another endpoint just to add simple `SELECT`, `ORDER BY`, `DESC`, `LIMIT`, clauses. These are all supported by setting `use_global_params=True` in `api.execute_query`:

```py
# /path/to/project/app.py
# ...
@app.route("/planets")
def get_planets():
    database = "test"
    query = "SELECT * from planets;"
    return api.execute_query(database, query, use_global_params=True)
```

What this does is add the `select`, `orderby`, `desc`, `limit` query arguments to the API endpoint. After setting `use_global_params=True`, try it out at `localhost:5000/planets?select=name&orderby=distance&desc=True&limit=3`:

```json
{
  "data": [
    {
      "name": "Neptune"
    },
    {
      "name": "Uranus"
    },
    {
      "name": "Saturn"
    }
  ],
  "query": "SELECT `name` from planets ORDER BY `distance` DESC LIMIT ?; [3]"
}
```

> **Note:** By default `limit` is set to `100` if no argument is passed. You can this behavior change by setting `api.config["LIMIT_DEFAULT"]` (set it to `0` to disable). The design choice was to prevent querying everything from a very large table.

### Custom SQL Queries
`WHERE` clause and more complex queries would be difficult to account for in a single API endpoint (although possible and may be implemented in the future). However, it is common that `WHERE` clauses are dealt with by using subpath parameters for instance `/planets/<planet>` may represent executing `SELECT * FROM planets WHERE name=<planet>`. This can be easily implemented as,

```py
@app.route("/planets/<planet>")
def get_planet(planet):
    database = "test"
    query = "SELECT * from planets WHERE name=?;"
    param = [planet]
    return api.execute_query(database, query, param, use_global_params=True)
```
> **Note:** The `WHERE` clause uses the placeholder `?` for its arguments. This is a security measure to prevent what's called SQL injection ([xkcd/327](https://xkcd.com/327/)). Different python SQL packages uses different syntax for this placeholder. See the appropriate documentation on query placeholders for you package (e.g., [sqlite3](https://docs.python.org/3/library/sqlite3.html)).

## Securing API Access
There are two parts to securing API access. The first is to authenticate the users is allowed to access the API (i.e., whether the user is logged in). Second is to check if the requested query is authorized to the user.

### Authentication

At its simplest, the first step to secure access to your API is to require a login. We begin by registering a method of authentication. Let's take a dummy example where we have a user `test` and password `test`. Right now our goal is to only allow access to our API if this user is properly logged in.

To register our authentication method, `astroapiserver.API` takes in a keyword parameter `authentication` which is a function that returns a dictionary with at least the user's name (called the payload) if success otherwise returns `False`. The function looks like this:

```py
# /path/to/project/app.py
...
##################
# DATABASE HANDLER
##################
...
def authenticate(username, password):
    """
    Returns the user payload (dict) if login is valid else returns False.
    """
    if username == "test" and password == "test":
        user_payload = {"username": username}
        return user_payload
    else:
        return False

#########################
# WEB AND ADMIN INTERFACE
#########################
app = Flask(__name__)
app.config["SECRET_KEY"] = os.urandom(16)
api = API(app, get_database=get_database, authenticate=authenticate)
...
```
Notice `app.config["SECRET_KEY"]` is set to some random unicode string. This is required and will be discussed later.

We then specify that the API endpoint `/planets` requires a login using the decorator `@api.login_required()`:

```py
# /path/to/project/app.py
...
@app.route("/planets")
@api.login_required()
def get_planets():
    database = "test"
    query = "SELECT * from planets;"
    return api.execute_query(database, query, use_global_params=True)
...
```

Without logging in, attempting to access `/planets` will return an Unauthorized 401 error. However `/planets/<planets>` is still publicly accessible since the `api.login_required` decorator is not applied to this route.

Now we need a way to actually login. As this is an API server, the natural way of logging in is through an API call. So, let's add the `/login` and `/logout` endpoints along with the homepage `/` to have a UI to log into:

```py
# /path/to/project/app.py
...
###############
# API ENDPOINTS
###############
@app.route("/login", methods=["POST"])
def login():
    username, password = (request.form.get("username"), request.form.get("password"))
    response = api.login(username, password)

    if response is False:
        abort(401)
    else:
        return response


@app.route("/logout", methods=["POST"])
def logout():
    response = api.logout()
    return response
...
```

Where the UI is the homepage `templates/home.html` is a designed as a very simple login form:

```html
<!doctype html>
<html lang='en'>

<head>
    <meta charset="UTF-8">
    <title>Placeholder</title>
    <meta name="viewport" content="width=device-width, initial-scale=1, shink-to-fit=no">
</head>

<body>
{% if username %}
Current User: {{ username }}
<br>
<form action="{{API_URL}}/logout" method="post">
    <input type="hidden" name="csrf_token" value="{{ csrf_token() }}"/>
    <input type="submit" value="Logout">
</form>

{% else %}
Current User: N/A
<br>
<form action="{{API_URL}}/login" method="post">
    <input type="text" name="username", placeholder="username">
    <br>
    <input type="password" name="password" placeholder="password">
    <br>
    <input type="submit" value="Login">
</form>
{% endif %}
</body>
</html>
```

Try it out at your homepage. Upon successful login, you'll be redirected back to where you submitted the login form (in this case home). That's because the `login` function above returns the response `api.login(username, password)` which is designed redirect you back where you came from (aka the `Referer` address).

### Authorization

<!--
* [x] Import and define `astroapiserver::API`
* [x] Define database handling
* [ ] Create authentication and authorization databases
* [ ] Define authentication and authorization functions
* [ ] Install simplejson (`pip install simplejson`)
* [ ] Define environment variables
    * `SECRET`
    * `JWT_SECRET`
    * `JWT_EXP`
    * (Optional) Store in env.json
-->