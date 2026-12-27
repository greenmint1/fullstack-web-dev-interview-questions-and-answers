# Flask Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about Flask, the Python web framework: 50 easy, 50 moderate and 50 advanced. The answers target Flask 3.1 (the 3.1.x line, latest release 3.1.3) on Python 3.9 or newer, and they use the current app factory, blueprint and extension patterns.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Flask?](#1-what-is-flask)
- [2: How is Flask different from Django?](#2-how-is-flask-different-from-django)
- [3: How do you install Flask?](#3-how-do-you-install-flask)
- [4: What does a minimal Flask app look like?](#4-what-does-a-minimal-flask-app-look-like)
- [5: What does the import name argument to Flask do?](#5-what-does-the-import-name-argument-to-flask-do)
- [6: How do you run a Flask app during development?](#6-how-do-you-run-a-flask-app-during-development)
- [7: What does the route decorator do?](#7-what-does-the-route-decorator-do)
- [8: How do you accept only certain HTTP methods on a route?](#8-how-do-you-accept-only-certain-http-methods-on-a-route)
- [9: What are the method shortcut decorators?](#9-what-are-the-method-shortcut-decorators)
- [10: How do you capture values from the URL?](#10-how-do-you-capture-values-from-the-url)
- [11: What converters can you use in a route path?](#11-what-converters-can-you-use-in-a-route-path)
- [12: What does url_for do?](#12-what-does-url_for-do)
- [13: How do you return a JSON response?](#13-how-do-you-return-a-json-response)
- [14: How do you set the HTTP status code of a response?](#14-how-do-you-set-the-http-status-code-of-a-response)
- [15: How do you read query string parameters?](#15-how-do-you-read-query-string-parameters)
- [16: How do you read form data from a POST request?](#16-how-do-you-read-form-data-from-a-post-request)
- [17: What is the request object?](#17-what-is-the-request-object)
- [18: How do you handle file uploads?](#18-how-do-you-handle-file-uploads)
- [19: What are Jinja2 templates in Flask?](#19-what-are-jinja2-templates-in-flask)
- [20: Does Jinja escape HTML automatically?](#20-does-jinja-escape-html-automatically)
- [21: What is template inheritance?](#21-what-is-template-inheritance)
- [22: Where do static files go?](#22-where-do-static-files-go)
- [23: What is the session in Flask?](#23-what-is-the-session-in-flask)
- [24: Why does the session need a secret key?](#24-why-does-the-session-need-a-secret-key)
- [25: What does flash do?](#25-what-does-flash-do)
- [26: How do you redirect a user?](#26-how-do-you-redirect-a-user)
- [27: How do you stop a request early with an HTTP error?](#27-how-do-you-stop-a-request-early-with-an-http-error)
- [28: What does the default 404 response look like?](#28-what-does-the-default-404-response-look-like)
- [29: How do you write a custom error handler?](#29-how-do-you-write-a-custom-error-handler)
- [30: What is the g object?](#30-what-is-the-g-object)
- [31: What is an application context?](#31-what-is-an-application-context)
- [32: What is a request context?](#32-what-is-a-request-context)
- [33: What is current_app?](#33-what-is-current_app)
- [34: How do you load configuration?](#34-how-do-you-load-configuration)
- [35: How do you load settings from environment variables?](#35-how-do-you-load-settings-from-environment-variables)
- [36: What does the DEBUG setting do?](#36-what-does-the-debug-setting-do)
- [37: What is a Flask CLI command?](#37-what-is-a-flask-cli-command)
- [38: What does the flask routes command show?](#38-what-does-the-flask-routes-command-show)
- [39: What is a blueprint?](#39-what-is-a-blueprint)
- [40: How do you register a blueprint?](#40-how-do-you-register-a-blueprint)
- [41: What is the Flask test client?](#41-what-is-the-flask-test-client)
- [42: How do you check a JSON response in a test?](#42-how-do-you-check-a-json-response-in-a-test)
- [43: What can a view function return?](#43-what-can-a-view-function-return)
- [44: What is Werkzeug?](#44-what-is-werkzeug)
- [45: What is WSGI?](#45-what-is-wsgi)
- [46: Which template engine does Flask use by default?](#46-which-template-engine-does-flask-use-by-default)
- [47: What is the difference between request.args and request.form?](#47-what-is-the-difference-between-requestargs-and-requestform)
- [48: How do you set a cookie in a response?](#48-how-do-you-set-a-cookie-in-a-response)
- [49: What does the app factory pattern mean?](#49-what-does-the-app-factory-pattern-mean)
- [50: What is a reasonable project layout for a small Flask app?](#50-what-is-a-reasonable-project-layout-for-a-small-flask-app)

### Moderate Questions (51-100)

- [51: How do you structure an app with blueprints and an app factory?](#51-how-do-you-structure-an-app-with-blueprints-and-an-app-factory)
- [52: What is the init_app pattern for extensions?](#52-what-is-the-init_app-pattern-for-extensions)
- [53: How do you use Flask-SQLAlchemy with the current API?](#53-how-do-you-use-flask-sqlalchemy-with-the-current-api)
- [54: How do you create database tables with Flask-SQLAlchemy?](#54-how-do-you-create-database-tables-with-flask-sqlalchemy)
- [55: What does Flask-Migrate do?](#55-what-does-flask-migrate-do)
- [56: How do you return consistent JSON errors from an API?](#56-how-do-you-return-consistent-json-errors-from-an-api)
- [57: What happens when a JSON body is missing or the wrong type?](#57-what-happens-when-a-json-body-is-missing-or-the-wrong-type)
- [58: How do you validate request data in Flask?](#58-how-do-you-validate-request-data-in-flask)
- [59: How do you add CSRF protection to forms?](#59-how-do-you-add-csrf-protection-to-forms)
- [60: How do you handle authentication with Flask-Login?](#60-how-do-you-handle-authentication-with-flask-login)
- [61: Why should you hash passwords with Werkzeug instead of storing them raw?](#61-why-should-you-hash-passwords-with-werkzeug-instead-of-storing-them-raw)
- [62: How do you implement token authentication for an API?](#62-how-do-you-implement-token-authentication-for-an-api)
- [63: What is a decorator-based access check in Flask?](#63-what-is-a-decorator-based-access-check-in-flask)
- [64: What do before_request and after_request do?](#64-what-do-before_request-and-after_request-do)
- [65: What is teardown_request and how is it different from after_request?](#65-what-is-teardown_request-and-how-is-it-different-from-after_request)
- [66: How do you manage a database connection per request?](#66-how-do-you-manage-a-database-connection-per-request)
- [67: What is the difference between teardown_request and teardown_appcontext?](#67-what-is-the-difference-between-teardown_request-and-teardown_appcontext)
- [68: How do you send a file as a download?](#68-how-do-you-send-a-file-as-a-download)
- [69: How do you limit the size of uploads?](#69-how-do-you-limit-the-size-of-uploads)
- [70: How do you stream a large response?](#70-how-do-you-stream-a-large-response)
- [71: How do you send server-sent events in Flask?](#71-how-do-you-send-server-sent-events-in-flask)
- [72: What is pagination and how do you do it in Flask?](#72-what-is-pagination-and-how-do-you-do-it-in-flask)
- [73: How do you enable CORS?](#73-how-do-you-enable-cors)
- [74: How do you add security headers to every response?](#74-how-do-you-add-security-headers-to-every-response)
- [75: How do you configure session cookies securely?](#75-how-do-you-configure-session-cookies-securely)
- [76: How do you handle environment-specific settings?](#76-how-do-you-handle-environment-specific-settings)
- [77: How do you load a .env file in Flask?](#77-how-do-you-load-a-env-file-in-flask)
- [78: What is the difference between .env and .flaskenv?](#78-what-is-the-difference-between-env-and-flaskenv)
- [79: How do you write tests for a Flask app with pytest?](#79-how-do-you-write-tests-for-a-flask-app-with-pytest)
- [80: What does TESTING = True change?](#80-what-does-testing--true-change)
- [81: How do you test a CLI command?](#81-how-do-you-test-a-cli-command)
- [82: How do you test code that needs the request object?](#82-how-do-you-test-code-that-needs-the-request-object)
- [83: How do you keep tests isolated from each other?](#83-how-do-you-keep-tests-isolated-from-each-other)
- [84: How do you mock an external API call in a Flask test?](#84-how-do-you-mock-an-external-api-call-in-a-flask-test)
- [85: What is the difference between a view that returns a Response and one that returns a tuple?](#85-what-is-the-difference-between-a-view-that-returns-a-response-and-one-that-returns-a-tuple)
- [86: How do you run background work that should not block a request?](#86-how-do-you-run-background-work-that-should-not-block-a-request)
- [87: How do you use Celery with Flask?](#87-how-do-you-use-celery-with-flask)
- [88: How do you handle a request timeout for slow external calls?](#88-how-do-you-handle-a-request-timeout-for-slow-external-calls)
- [89: How do you add rate limiting?](#89-how-do-you-add-rate-limiting)
- [90: How do you cache a view with Flask-Caching?](#90-how-do-you-cache-a-view-with-flask-caching)
- [91: How do you use the Jinja2 context processor?](#91-how-do-you-use-the-jinja2-context-processor)
- [92: How do you add a custom template filter?](#92-how-do-you-add-a-custom-template-filter)
- [93: How does url_for work with blueprints?](#93-how-does-url_for-work-with-blueprints)
- [94: What are nested blueprints?](#94-what-are-nested-blueprints)
- [95: What is the difference between a 301 and a 302 redirect?](#95-what-is-the-difference-between-a-301-and-a-302-redirect)
- [96: How do you make a route match with or without a trailing slash?](#96-how-do-you-make-a-route-match-with-or-without-a-trailing-slash)
- [97: How do you define a custom URL converter?](#97-how-do-you-define-a-custom-url-converter)
- [98: How do you log from a Flask app?](#98-how-do-you-log-from-a-flask-app)
- [99: How do you run a Flask app in production?](#99-how-do-you-run-a-flask-app-in-production)
- [100: How do you handle a Flask app behind a reverse proxy?](#100-how-do-you-handle-a-flask-app-behind-a-reverse-proxy)

### Advanced Questions (101-150)

- [101: Walk through what happens when Flask handles a request.](#101-walk-through-what-happens-when-flask-handles-a-request)
- [102: How does Flask keep request data separate between threads?](#102-how-does-flask-keep-request-data-separate-between-threads)
- [103: What is a LocalProxy?](#103-what-is-a-localproxy)
- [104: What is the difference between the app context and the request context stack?](#104-what-is-the-difference-between-the-app-context-and-the-request-context-stack)
- [105: How do async views work in Flask?](#105-how-do-async-views-work-in-flask)
- [106: What are the limits of async views in Flask?](#106-what-are-the-limits-of-async-views-in-flask)
- [107: How do you run Flask under an ASGI server?](#107-how-do-you-run-flask-under-an-asgi-server)
- [108: How do you choose between threads, processes and gevent for Gunicorn?](#108-how-do-you-choose-between-threads-processes-and-gevent-for-gunicorn)
- [109: Why is the Flask development server unsafe for production?](#109-why-is-the-flask-development-server-unsafe-for-production)
- [110: What is the Werkzeug debugger PIN and why does it matter?](#110-what-is-the-werkzeug-debugger-pin-and-why-does-it-matter)
- [111: What is server-side template injection in Flask?](#111-what-is-server-side-template-injection-in-flask)
- [112: How do you prevent path traversal when serving files?](#112-how-do-you-prevent-path-traversal-when-serving-files)
- [113: How does Flask protect session data?](#113-how-does-flask-protect-session-data)
- [114: How do you rotate the secret key without logging out all users?](#114-how-do-you-rotate-the-secret-key-without-logging-out-all-users)
- [115: What is the risk of an open redirect and how do you prevent it?](#115-what-is-the-risk-of-an-open-redirect-and-how-do-you-prevent-it)
- [116: How do you protect a Flask app against SQL injection?](#116-how-do-you-protect-a-flask-app-against-sql-injection)
- [117: How should you handle sensitive data in logs?](#117-how-should-you-handle-sensitive-data-in-logs)
- [118: How do you design a Flask app for horizontal scaling?](#118-how-do-you-design-a-flask-app-for-horizontal-scaling)
- [119: What is the N+1 query problem in a Flask app with SQLAlchemy?](#119-what-is-the-n1-query-problem-in-a-flask-app-with-sqlalchemy)
- [120: How do you manage database connections in Gunicorn with many workers?](#120-how-do-you-manage-database-connections-in-gunicorn-with-many-workers)
- [121: How do you add HTTP caching headers to a view?](#121-how-do-you-add-http-caching-headers-to-a-view)
- [122: How do you structure a large app so that extensions do not cause circular imports?](#122-how-do-you-structure-a-large-app-so-that-extensions-do-not-cause-circular-imports)
- [123: How do you customize the JSON output of Flask?](#123-how-do-you-customize-the-json-output-of-flask)
- [124: How do you customize the request or response class?](#124-how-do-you-customize-the-request-or-response-class)
- [125: What is a signal in Flask and when do you use one?](#125-what-is-a-signal-in-flask-and-when-do-you-use-one)
- [126: How do you test a Flask app that uses a database without slowing down the suite?](#126-how-do-you-test-a-flask-app-that-uses-a-database-without-slowing-down-the-suite)
- [127: How do you test a view that depends on an extension such as Flask-Login?](#127-how-do-you-test-a-view-that-depends-on-an-extension-such-as-flask-login)
- [128: How do you write a test for the error handler behavior in production mode?](#128-how-do-you-write-a-test-for-the-error-handler-behavior-in-production-mode)
- [129: How would you migrate a Flask 2.x app to Flask 3.x?](#129-how-would-you-migrate-a-flask-2x-app-to-flask-3x)
- [130: How do blueprint error handlers differ from app error handlers?](#130-how-do-blueprint-error-handlers-differ-from-app-error-handlers)
- [131: How do you design an API for file uploads that may be large?](#131-how-do-you-design-an-api-for-file-uploads-that-may-be-large)
- [132: How do you stream a large upload without loading it into memory?](#132-how-do-you-stream-a-large-upload-without-loading-it-into-memory)
- [133: How do you debug a 500 error that only happens in production?](#133-how-do-you-debug-a-500-error-that-only-happens-in-production)
- [134: How do you add tracing to a Flask app?](#134-how-do-you-add-tracing-to-a-flask-app)
- [135: How do you implement health checks for a Flask service?](#135-how-do-you-implement-health-checks-for-a-flask-service)
- [136: How do you handle graceful shutdown in a Flask service?](#136-how-do-you-handle-graceful-shutdown-in-a-flask-service)
- [137: How do you use DispatcherMiddleware to mount a Flask app under a path?](#137-how-do-you-use-dispatchermiddleware-to-mount-a-flask-app-under-a-path)
- [138: How do you make a Flask app idempotent for POST requests?](#138-how-do-you-make-a-flask-app-idempotent-for-post-requests)
- [139: How do you handle a database transaction that spans several writes?](#139-how-do-you-handle-a-database-transaction-that-spans-several-writes)
- [140: How do you protect a Flask app from brute force logins?](#140-how-do-you-protect-a-flask-app-from-brute-force-logins)
- [141: What are the trade-offs between Flask and FastAPI for a new API?](#141-what-are-the-trade-offs-between-flask-and-fastapi-for-a-new-api)
- [142: How do you structure a Flask app with multiple API versions?](#142-how-do-you-structure-a-flask-app-with-multiple-api-versions)
- [143: How do you safely run a Flask app inside a Docker container?](#143-how-do-you-safely-run-a-flask-app-inside-a-docker-container)
- [144: How do you handle time zones in a Flask app?](#144-how-do-you-handle-time-zones-in-a-flask-app)
- [145: What is the role of the WSGI environ dictionary and when would you use it?](#145-what-is-the-role-of-the-wsgi-environ-dictionary-and-when-would-you-use-it)
- [146: How do you write a custom WSGI middleware for Flask?](#146-how-do-you-write-a-custom-wsgi-middleware-for-flask)
- [147: How do you test performance of a Flask endpoint?](#147-how-do-you-test-performance-of-a-flask-endpoint)
- [148: How would you design a rate limit that works across several Gunicorn workers?](#148-how-would-you-design-a-rate-limit-that-works-across-several-gunicorn-workers)
- [149: How do you handle secrets rotation for database credentials in Flask?](#149-how-do-you-handle-secrets-rotation-for-database-credentials-in-flask)
- [150: Describe how you would debug a memory leak in a long-running Flask worker.](#150-describe-how-you-would-debug-a-memory-leak-in-a-long-running-flask-worker)

---

# Easy Questions (1-50)

## 1: What is Flask?

Flask is a lightweight web framework for Python. It gives you the basics you need to build web apps and APIs: routing, requests, responses, templates and sessions. Flask is often called a micro framework because it does not decide for you which database, form library or auth system to use. You add those with extensions when you need them.

## 2: How is Flask different from Django?

Django is a full-stack framework with an ORM, admin panel, auth system and project layout built in. Flask starts small and leaves those choices to you. Django suits large apps where you want conventions decided up front. Flask suits small services, APIs and apps where you want to pick each part yourself.

## 3: How do you install Flask?

Create a virtual environment first, then install the package from PyPI. The package name is `flask`.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install flask
```

## 4: What does a minimal Flask app look like?

A minimal app creates a `Flask` object and registers at least one route with a decorator.

```python
from flask import Flask

app = Flask(__name__)


@app.route("/")
def index():
    return "Hello, world!"
```

## 5: What does the import name argument to Flask do?

Flask uses the `__name__` argument to find the location of your app. It uses that location to find templates and static files next to the module. When you run the file directly, `__name__` is `"__main__"`, and Flask still resolves the folder correctly.

## 6: How do you run a Flask app during development?

Use the `flask` command with the `--app` option, then add `--debug` to turn on the reloader and the debugger.

```bash
flask --app app run --debug
```

The server runs on `http://127.0.0.1:5000` by default. You can also call `app.run()` inside `if __name__ == "__main__":`, but the `flask` command is the usual choice.

## 7: What does the route decorator do?

`@app.route()` links a URL path to a Python function, called a view function. When a request matches the path, Flask calls the function and sends its return value back as the response.

## 8: How do you accept only certain HTTP methods on a route?

Pass a `methods` list to the route decorator. Routes accept only GET by default, so add POST when a route needs to receive form data or JSON.

```python
@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        return "Logging in"
    return "Show the login form"
```

## 9: What are the method shortcut decorators?

Flask 2.0 added `@app.get()`, `@app.post()`, `@app.put()`, `@app.delete()` and `@app.patch()`. They do the same thing as `@app.route()` with one method, and they make REST style code easier to read.

```python
@app.get("/users")
def list_users():
    return {"users": []}
```

## 10: How do you capture values from the URL?

Put the name in angle brackets in the path. The function receives it as an argument with the same name.

```python
@app.get("/users/<int:user_id>")
def show_user(user_id):
    return f"User {user_id}"
```

## 11: What converters can you use in a route path?

The built-in converters are `string` (the default), `int`, `float`, `path` (which also accepts slashes) and `uuid`. An `int` converter only matches digits, so `/users/abc` returns a 404 without calling your function.

## 12: What does url_for do?

`url_for()` builds a URL from a view function name instead of a hard-coded path. If you rename the URL later, the links built with `url_for()` still work. It also handles static files and external URLs when you pass `_external=True`.

```python
from flask import url_for

url_for("show_user", user_id=42)  # "/users/42"
```

## 13: How do you return a JSON response?

Return a dict or list from a view and Flask converts it to JSON. You can also call `jsonify()` when you want to set a status code or headers in the same call.

```python
from flask import jsonify


@app.get("/health")
def health():
    return jsonify(status="ok"), 200
```

## 14: How do you set the HTTP status code of a response?

Return a tuple of the body and the status code, such as `return "Not here", 404`. You can also return a `Response` object, which lets you set headers and cookies too.

## 15: How do you read query string parameters?

Use `request.args`. It is a dictionary-like object. Use `.get()` with a default when the parameter is optional.

```python
from flask import request


@app.get("/search")
def search():
    term = request.args.get("q", "")
    return f"Searching for {term}"
```

## 16: How do you read form data from a POST request?

Use `request.form` for HTML form fields. Use `request.get_json()` for JSON bodies. Both are available inside a view function during the request.

## 17: What is the request object?

`request` is a proxy to the current incoming request. It holds the method, headers, query arguments, form data, uploaded files, cookies and the body. Flask makes it available only while a request is being handled, so you import it at the top of the module and use it inside views.

## 18: How do you handle file uploads?

Use `request.files`, read the file from it, and save it with `save()`. Use `secure_filename()` from Werkzeug on the name the user sent, so the path cannot escape the upload folder.

```python
from werkzeug.utils import secure_filename


@app.post("/upload")
def upload():
    file = request.files["avatar"]
    file.save(f"uploads/{secure_filename(file.filename)}")
    return "Saved", 201
```

## 19: What are Jinja2 templates in Flask?

Flask uses Jinja2 to render HTML. You keep templates in a `templates` folder and call `render_template()` with the file name and any variables. Jinja fills in `{{ variable }}` placeholders and runs control blocks like `{% for %}` and `{% if %}`.

```python
from flask import render_template


@app.get("/")
def home():
    return render_template("home.html", title="Home")
```

## 20: Does Jinja escape HTML automatically?

Yes. Jinja escapes values inside `{{ }}` for HTML templates by default, so user input such as `<script>` is shown as text. You turn that off with the `|safe` filter, so only do that for content you trust.

## 21: What is template inheritance?

A base template defines the shared layout with `{% block name %}` placeholders. Child templates use `{% extends "base.html" %}` and fill in the blocks they need. This keeps the header, footer and navigation in one place.

## 22: Where do static files go?

Put CSS, JavaScript and images in a `static` folder in your project. Link to them with `url_for("static", filename="style.css")` so the path stays correct when you change the app's URL layout.

## 23: What is the session in Flask?

`session` is a dictionary that stores data between requests for one browser. Flask stores it in a signed cookie, so the user cannot change it without the secret key. Store small values there, such as a user ID, and keep larger data on the server.

## 24: Why does the session need a secret key?

Flask signs the session cookie with `SECRET_KEY` so it can detect tampering. Without the key, session data is not safe. Set it from an environment variable, never in source code.

```python
import os

app.config["SECRET_KEY"] = os.environ["SECRET_KEY"]
```

## 25: What does flash do?

`flash()` stores a short message in the session for the next request. You usually call it before a redirect, then show the messages in the template with `get_flashed_messages()`.

## 26: How do you redirect a user?

Use `redirect()` with a URL, usually built with `url_for()`. Pass a status code such as 303 after a form POST to send the browser to a GET page.

```python
from flask import redirect, url_for


@app.post("/save")
def save():
    return redirect(url_for("home"), code=303)
```

## 27: How do you stop a request early with an HTTP error?

Call `abort()` with the status code. For example, `abort(404)` stops the view and sends a 404 response. Flask uses the same mechanism for errors such as 400 and 403.

## 28: What does the default 404 response look like?

Flask returns an HTML page with the status and a short message when no route matches or when you call `abort(404)`. You can replace it with a custom handler using `@app.errorhandler(404)`.

## 29: How do you write a custom error handler?

Decorate a function with `@app.errorhandler()` and pass the status code or exception class. The function returns the response body and status.

```python
@app.errorhandler(404)
def not_found(error):
    return {"error": "Not found"}, 404
```

## 30: What is the g object?

`g` is a place to store data for the duration of one request or app context, such as a database connection or the current user. Its value is not shared between requests. Use `g` for request-scoped values, and use `session` for data that must survive across requests.

## 31: What is an application context?

An application context lets code access `current_app` and `g` even when no request is running, such as in a CLI command or a script. Flask pushes one automatically for each request. You can create one yourself with `with app.app_context():`.

## 32: What is a request context?

A request context holds the `request` and `session` objects for one HTTP request. Flask creates it for each incoming request and also pushes an application context along with it. Outside a request, you need `app.test_request_context()` to use `request`.

## 33: What is current_app?

`current_app` is a proxy to the application handling the current context. Use it inside code that lives in a blueprint or extension, where importing `app` would cause a circular import.

## 34: How do you load configuration?

Use `app.config`, which behaves like a dictionary. You can set values directly, load them from a Python object with `app.config.from_object()`, or read them from a file with `app.config.from_pyfile()`.

```python
app.config.from_object("config.DevelopmentConfig")
```

## 35: How do you load settings from environment variables?

Use `app.config.from_prefixed_env()`. It loads every environment variable that starts with `FLASK_` and removes the prefix. It also converts JSON values, so `FLASK_DEBUG_MODE=true` becomes the key `DEBUG_MODE` with a Python bool.

## 36: What does the DEBUG setting do?

`DEBUG` turns on the interactive debugger and the reloader. The debugger shows full tracebacks in the browser, so never enable it in production. Use `flask --debug` or `app.run(debug=True)` in development only.

## 37: What is a Flask CLI command?

A CLI command is a function you register with `@app.cli.command()`. You run it with `flask <name>`. This is the standard way to create database tables, seed data or run maintenance jobs.

```python
@app.cli.command("hello")
def hello():
    print("Hello from the command line")
```

## 38: What does the flask routes command show?

`flask routes` lists every registered URL rule with its endpoint name and allowed methods. It helps you check which URLs exist and which view function handles each one.

## 39: What is a blueprint?

A blueprint is a group of routes, templates and other handlers that you can register on an app. Use blueprints to split a large app into modules, such as `auth` and `api`, and to reuse the same code in more than one app.

```python
from flask import Blueprint

bp = Blueprint("auth", __name__, url_prefix="/auth")


@bp.get("/login")
def login():
    return "Login page"
```

## 40: How do you register a blueprint?

Call `app.register_blueprint(bp)` on the app. Pass `url_prefix` to add a path prefix to every route in the blueprint when you register it.

## 41: What is the Flask test client?

The test client sends requests to your app without starting a server. You get it from `app.test_client()`, call `get()` or `post()` on it, and check the returned response. Tests run faster this way, and you can inspect status codes, headers and bodies.

```python
def test_home(client):
    response = client.get("/")
    assert response.status_code == 200
```

## 42: How do you check a JSON response in a test?

Call `response.get_json()` on the result of a test client request. It parses the body and returns a dict or list, so you can compare values in assertions.

## 43: What can a view function return?

A view can return a string (sent as HTML or plain text), a dict or list (sent as JSON), a `Response` object, or a tuple of body, status and optional headers. Flask turns each of these into a full HTTP response. Returning anything else, such as `None`, raises an error.

## 44: What is Werkzeug?

Werkzeug is the WSGI toolkit that Flask is built on. It provides the request and response objects, URL routing, the development server and the debugger. You rarely import Werkzeug directly, but you will see it in error messages and when you need helpers like `secure_filename()`.

## 45: What is WSGI?

WSGI is the standard interface between Python web apps and web servers. A WSGI app is a callable that receives the request environment and returns a response. Flask is a WSGI app, so you can run it with any WSGI server such as Gunicorn or uWSGI.

## 46: Which template engine does Flask use by default?

Flask uses Jinja2 by default. You can use another engine, but Jinja2 is the one the Flask docs and the built-in helpers like `render_template()` are designed around.

## 47: What is the difference between request.args and request.form?

`request.args` holds values from the query string in the URL, such as `?page=2`. `request.form` holds values from a form body sent with POST or PUT. Use `args` for filters and options, and `form` for data the user submits.

## 48: How do you set a cookie in a response?

Build a response object with `make_response()` or `Response`, then call `set_cookie()` on it. Read cookies later with `request.cookies.get()`.

```python
from flask import make_response


@app.get("/theme")
def set_theme():
    response = make_response("Theme saved")
    response.set_cookie("theme", "dark", max_age=60 * 60 * 24 * 30)
    return response
```

## 49: What does the app factory pattern mean?

An app factory is a function, usually named `create_app()`, that builds and returns a new `Flask` object. Tests and different environments can each call the factory with their own config. It also avoids importing a global app object that other modules would depend on.

## 50: What is a reasonable project layout for a small Flask app?

Put the app code in a package, for example `myapp/`, with `__init__.py` holding `create_app()`, plus `templates/`, `static/`, a `views` or `blueprints` folder, and a `tests/` folder beside them. Keep configuration in a `config.py` module and dependencies in `requirements.txt`, and run the app with `flask --app myapp run --debug`.

# Moderate Questions (51-100)

## 51: How do you structure an app with blueprints and an app factory?

Put `create_app()` in `myapp/__init__.py`. Inside it, create the app, load config, initialize extensions and register each blueprint. The blueprints live in their own modules and do not import the app object, which keeps the import graph simple.

```python
from flask import Flask
from myapp.auth import bp as auth_bp


def create_app(config_name="myapp.config.Development"):
    app = Flask(__name__)
    app.config.from_object(config_name)
    app.register_blueprint(auth_bp)
    return app
```

## 52: What is the init_app pattern for extensions?

Most Flask extensions are created once at module level without an app, then connected to the app inside the factory with `init_app()`. This lets one extension object serve many app instances, such as one per test.

```python
from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()


def create_app():
    app = Flask(__name__)
    db.init_app(app)
    return app
```

## 53: How do you use Flask-SQLAlchemy with the current API?

Flask-SQLAlchemy 3.x and later use SQLAlchemy 2.0 style models with `Mapped` type hints. Define a model class from `db.Model`, call `db.init_app()`, and use `db.session` to add and query rows. Load rows by primary key with `db.session.get()`, which replaces the older `Model.query.get()`.

```python
from sqlalchemy.orm import Mapped, mapped_column
from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()


class User(db.Model):
    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(unique=True)


user = db.session.get(User, 1)
```

## 54: How do you create database tables with Flask-SQLAlchemy?

Call `db.create_all()` inside an app context. It creates tables for models that do not exist yet, but it does not change existing tables. For real projects, use migrations so schema changes are tracked.

## 55: What does Flask-Migrate do?

Flask-Migrate wraps Alembic and adds `flask db` commands. You run `flask db init` once, then `flask db migrate -m "message"` to generate a migration from model changes, and `flask db upgrade` to apply it. Commit the generated migration files to version control.

## 56: How do you return consistent JSON errors from an API?

Register an error handler for `HTTPException` and for your own exceptions. Return a dict with a code and message, and keep the original status code. This way clients always receive the same error shape.

```python
from werkzeug.exceptions import HTTPException


@app.errorhandler(HTTPException)
def handle_http_error(error):
    return {"error": error.name, "message": error.description}, error.code
```

## 57: What happens when a JSON body is missing or the wrong type?

`request.get_json()` returns a 415 Unsupported Media Type error when the `Content-Type` header is not JSON. If the body is invalid JSON, it returns a 400 Bad Request. Pass `silent=True` to get `None` instead of an error when you want to handle it yourself.

## 58: How do you validate request data in Flask?

Flask does not validate data for you. Common choices are Pydantic, Marshmallow and WTForms. A typical flow is to parse the JSON, pass it to a schema, and return a 400 response with the validation errors if the check fails.

## 59: How do you add CSRF protection to forms?

Use Flask-WTF's `CSRFProtect`. Call `CSRFProtect(app)` once, add the hidden CSRF token to each HTML form, and the library rejects POST, PUT, PATCH and DELETE requests that lack a valid token. For JavaScript clients, send the token in an `X-CSRFToken` header.

```python
from flask_wtf.csrf import CSRFProtect

csrf = CSRFProtect()
csrf.init_app(app)
```

## 60: How do you handle authentication with Flask-Login?

Create a `LoginManager`, call `init_app()`, and set a `user_loader` callback that returns a user for an ID. Call `login_user()` after a successful password check, and protect views with `@login_required`. Flask-Login manages the session cookie for you.

## 61: Why should you hash passwords with Werkzeug instead of storing them raw?

Werkzeug provides `generate_password_hash()` and `check_password_hash()`. The hash uses a salt and a slow algorithm, so a leaked database does not reveal the passwords. Never store plain text passwords, and never log them.

```python
from werkzeug.security import check_password_hash, generate_password_hash

hashed = generate_password_hash("correct horse")
check_password_hash(hashed, "correct horse")  # True
```

## 62: How do you implement token authentication for an API?

Issue a signed token after login, such as a JWT from PyJWT or a random token stored in the database, and require it in an `Authorization: Bearer` header. Write a decorator that reads the header, validates the token and sets `g.user`. Return a 401 response when the token is missing or invalid.

## 63: What is a decorator-based access check in Flask?

A decorator wraps a view and runs a check before the view. You use `functools.wraps` so the wrapped function keeps its name for `url_for()`. The decorator returns `abort(403)` or a redirect when the check fails.

```python
from functools import wraps
from flask import abort, g


def admin_required(view):
    @wraps(view)
    def wrapper(*args, **kwargs):
        if not g.get("user") or not g.user.is_admin:
            abort(403)
        return view(*args, **kwargs)
    return wrapper
```

## 64: What do before_request and after_request do?

`before_request` runs before each view and can return a response to stop the request early. `after_request` runs after the view and receives the response object, which it must return. Use them for logging, auth checks and adding headers.

## 65: What is teardown_request and how is it different from after_request?

`teardown_request` runs after every request, even when the view raised an error. `after_request` runs only when the view finished without an unhandled exception. Use teardown functions for cleanup, such as closing a connection.

## 66: How do you manage a database connection per request?

Open the connection in a `before_request` or lazily on first use, store it on `g`, and close it in `teardown_appcontext`. Flask-SQLAlchemy does most of this for you by scoping the session to the app context and removing it at teardown.

## 67: What is the difference between teardown_request and teardown_appcontext?

`teardown_request` runs at the end of each request. `teardown_appcontext` runs when the app context is popped, which also happens after CLI commands and manual `with app.app_context()` blocks. Put cleanup for resources that CLI commands also use in `teardown_appcontext`.

## 68: How do you send a file as a download?

Use `send_file()` for a single file, or `send_from_directory()` when the file lives in a folder and the name comes from the URL. Both return a proper response with the right content type. Pass `as_attachment=True` to make the browser download the file.

```python
from flask import send_from_directory


@app.get("/files/<path:name>")
def download(name):
    return send_from_directory("storage", name, as_attachment=True)
```

## 69: How do you limit the size of uploads?

Set `MAX_CONTENT_LENGTH` in the config, in bytes. When a request body is larger, Flask returns a 413 Request Entity Too Large response before your view reads the body.

```python
app.config["MAX_CONTENT_LENGTH"] = 16 * 1024 * 1024  # 16 MB
```

## 70: How do you stream a large response?

Return a generator wrapped in `Response`. If the generator reads request data or the session, wrap it with `stream_with_context()` so the request context stays alive while it runs.

```python
from flask import Response, stream_with_context


@app.get("/export")
def export():
    def rows():
        for i in range(1000):
            yield f"{i}\n"
    return Response(stream_with_context(rows()), mimetype="text/plain")
```

## 71: How do you send server-sent events in Flask?

Return a `Response` with `mimetype="text/event-stream"` and a generator that yields lines in the SSE format, such as `data: hello\n\n`. The browser's `EventSource` API reads them. Use `stream_with_context` if the generator needs the request.

## 72: What is pagination and how do you do it in Flask?

Pagination returns one page of results at a time. Read `page` and `per_page` from `request.args`, clamp the values to safe limits, then query with an offset and limit. Flask-SQLAlchemy's `db.paginate()` does this for SQLAlchemy queries.

## 73: How do you enable CORS?

Use the Flask-CORS extension with `CORS(app)` for simple setups, or pass a list of allowed origins for production. You can also add the headers yourself in an `after_request` handler. Never allow every origin for an API that uses cookies.

## 74: How do you add security headers to every response?

Use an `after_request` handler to set headers such as `Content-Security-Policy`, `X-Content-Type-Options` and `Strict-Transport-Security`. Flask-Talisman is a common extension that sets these headers for you.

## 75: How do you configure session cookies securely?

Set `SESSION_COOKIE_SECURE` to `True` so the cookie is sent only over HTTPS. Keep `SESSION_COOKIE_HTTPONLY` on, so JavaScript cannot read it, and set `SESSION_COOKIE_SAMESITE` to `"Lax"` or `"Strict"`.

```python
app.config.update(
    SESSION_COOKIE_SECURE=True,
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SAMESITE="Lax",
)
```

## 76: How do you handle environment-specific settings?

Create a config class for each environment, such as `Development`, `Testing` and `Production`, with a shared base class. Pick the class in the factory from an environment variable. Keep secrets out of the classes and read them from the environment.

```python
import os


class Config:
    SECRET_KEY = os.environ.get("SECRET_KEY")


class Development(Config):
    DEBUG = True


class Production(Config):
    DEBUG = False
```

## 77: How do you load a .env file in Flask?

Install `python-dotenv`. When it is installed, the `flask` command loads `.env` and `.flaskenv` files automatically before it starts the app. Keep `.env` out of version control, and commit an example file with the variable names only.

## 78: What is the difference between .env and .flaskenv?

`.flaskenv` holds settings for Flask itself, such as `FLASK_APP` and `FLASK_DEBUG`, and is meant to be committed. `.env` holds private values such as secret keys and database passwords. Flask loads `.env` after `.flaskenv`, so values in `.env` win.

## 79: How do you write tests for a Flask app with pytest?

Create a fixture that builds the app with the testing config and yields the test client. Write tests that call the client and assert on the response. Use a separate test database so tests do not touch real data.

```python
import pytest
from myapp import create_app


@pytest.fixture
def client():
    app = create_app("myapp.config.Testing")
    with app.test_client() as client:
        yield client
```

## 80: What does TESTING = True change?

`TESTING` makes Flask propagate exceptions to the test client instead of turning them into 500 responses, so tests fail with the real error. Most projects set it in the testing config.

## 81: How do you test a CLI command?

Use `app.test_cli_runner()`. Call `invoke()` with the command name and arguments, then check `result.exit_code` and `result.output`.

```python
def test_hello_command(app):
    runner = app.test_cli_runner()
    result = runner.invoke(args=["hello"])
    assert "Hello" in result.output
```

## 82: How do you test code that needs the request object?

Use `app.test_request_context()` in a `with` block. It pushes a request context with the URL and data you choose, so code that reads `request` or `session` runs as it would in a real request.

## 83: How do you keep tests isolated from each other?

Create a new app for each test or each test module, use an in-memory or throwaway database, and roll back or drop the tables after each test. Shared module-level state, such as a global app object with mutated config, makes tests depend on run order.

## 84: How do you mock an external API call in a Flask test?

Patch the function that makes the HTTP call with `unittest.mock.patch` or the `mocker` fixture from pytest-mock. Point the patch at the name where your view imports it, not where the library defines it. Then assert the view handled the mocked response.

## 85: What is the difference between a view that returns a Response and one that returns a tuple?

Both produce the same HTTP response. A tuple is shorthand that Flask turns into a `Response` object, so `return body, 201, {"X-Id": "5"}` is equal to building the response yourself. Use the explicit `Response` form when you need to modify the response in several steps.

## 86: How do you run background work that should not block a request?

Flask runs each request in its own worker, so a slow task still holds that worker. Send slow work to a task queue such as Celery, RQ or Dramatiq. The view queues the job and returns a 202 response with a job ID that the client can poll.

## 87: How do you use Celery with Flask?

Create the Celery app inside the Flask app factory and set the broker URL in the config. Wrap tasks so they run inside the Flask app context, because tasks run in a separate process and do not have a request or app context.

## 88: How do you handle a request timeout for slow external calls?

Set a timeout on the HTTP client, such as `requests.get(url, timeout=5)` or `httpx.get(url, timeout=5)`. Without a timeout, a stuck upstream service holds your worker until the server kills it.

## 89: How do you add rate limiting?

Use the Flask-Limiter extension. Create a `Limiter` with a key function such as the client IP address, attach it to the app, then decorate views with `@limiter.limit("10 per minute")`. Use a shared storage backend, such as Redis, when you run more than one process.

## 90: How do you cache a view with Flask-Caching?

Create a `Cache` object with the app and a backend type in the config, then decorate the view with `@cache.cached(timeout=60)`. The result is stored for 60 seconds. Use `cache.memoize()` for functions that take arguments.

## 91: How do you use the Jinja2 context processor?

Decorate a function with `@app.context_processor` and return a dict. Every template rendered by the app then receives those values, which is useful for the current year, the logged-in user or menu data.

## 92: How do you add a custom template filter?

Decorate a function with `@app.template_filter("name")`. You can then use it in templates with the pipe syntax, such as `{{ price|currency }}`. Register a filter with a clear name so templates stay readable.

## 93: How does url_for work with blueprints?

Blueprint endpoints are named with the blueprint name first, then a dot, then the view name, such as `url_for("auth.login")`. This avoids conflicts when two blueprints have a view with the same function name.

## 94: What are nested blueprints?

A blueprint can register another blueprint with `parent.register_blueprint(child)`. The child routes get the parent's prefix, and the child's endpoints are named with both names, such as `api.users.list`. Use nested blueprints for versioned APIs such as `/api/v1`.

## 95: What is the difference between a 301 and a 302 redirect?

A 301 means the page moved permanently, so browsers and search engines may cache the new location. A 302 means a temporary move. Flask's `redirect()` uses 302 by default, and you pass `code=301` when the change is permanent.

## 96: How do you make a route match with or without a trailing slash?

Define the route with a trailing slash, such as `/users/`. Flask redirects `/users` to `/users/` with a redirect status (308 in current Werkzeug). If you define the route without the slash, a request with the slash returns a 404. Pick one style and keep it consistent.

## 97: How do you define a custom URL converter?

Subclass `werkzeug.routing.BaseConverter`, implement `to_python()` and `to_url()`, then add the class to `app.url_map.converters` under a name. You can then use `<name:value>` in route paths.

```python
from werkzeug.routing import BaseConverter


class ListConverter(BaseConverter):
    def to_python(self, value):
        return value.split(",")

    def to_url(self, values):
        return ",".join(values)


app.url_map.converters["list"] = ListConverter
```

## 98: How do you log from a Flask app?

Use `app.logger`, which is a standard Python logger named after the app. Set the level and handlers in the config or in `create_app()`. Log errors with `app.logger.exception()` inside an error handler to include the traceback.

## 99: How do you run a Flask app in production?

Do not use `flask run` or `app.run()` in production. Run the app with a WSGI server such as Gunicorn behind a reverse proxy like Nginx. Set `DEBUG` to off and load secrets from the environment.

```bash
gunicorn -w 4 -b 0.0.0.0:8000 "myapp:create_app()"
```

## 100: How do you handle a Flask app behind a reverse proxy?

Proxies change the scheme, host and client IP that the app sees. Wrap the WSGI app with Werkzeug's `ProxyFix` and set how many proxy hops to trust, so `request.remote_addr`, `url_for(_external=True)` and HTTPS detection are correct. Trust only as many hops as your proxy setup actually has.

```python
from werkzeug.middleware.proxy_fix import ProxyFix

app.wsgi_app = ProxyFix(app.wsgi_app, x_for=1, x_proto=1, x_host=1)
```

# Advanced Questions (101-150)

## 101: Walk through what happens when Flask handles a request.

Flask receives the WSGI call and creates a `Request` object. It pushes a request context, which also pushes an app context. It matches the URL against the `url_map`, runs `before_request` functions, calls the view, converts the return value into a `Response`, runs `after_request` functions, and then runs the teardown functions. Finally it pops the contexts and returns the response to the server.

## 102: How does Flask keep request data separate between threads?

Flask keeps the active contexts in `contextvars`, which work per thread and per async task. Proxies such as `request`, `g` and `session` look up the current context on each access. Each thread, and each async task, sees only its own request.

## 103: What is a LocalProxy?

A LocalProxy is an object that forwards attribute access to whatever object is in the current context. Werkzeug provides it. When you write `request.method`, the proxy finds the current request and returns its method. This is why you can import `request` once at module level.

## 104: What is the difference between the app context and the request context stack?

The request context stack holds one entry per active request, and each entry pushes an app context. You can have an app context without a request, as in CLI commands. Nested app contexts are possible, but a request context always owns the app context it pushed. Accessing `request` outside a request context raises a `RuntimeError`.

## 105: How do async views work in Flask?

You define a view with `async def` and install Flask with the `async` extra, which adds `asgiref`. Flask runs the coroutine with `asgiref.sync.async_to_sync` inside the request. Each request still occupies a WSGI worker until the coroutine finishes, so async views help with I/O inside one request but do not make the server handle more connections.

## 106: What are the limits of async views in Flask?

Flask runs on WSGI, so each request still uses a thread or worker process for its full duration. Work that you start in the background and expect to keep running after the response is not reliable in a Flask view. Use an ASGI framework such as FastAPI or Quart when you need many concurrent long-lived connections.

## 107: How do you run Flask under an ASGI server?

Wrap the WSGI app with `asgiref.wsgi.WsgiToAsgi` and run it with an ASGI server such as Uvicorn. This works for simple cases, but streaming, websockets and long-lived connections are not supported the same way as native ASGI frameworks. Treat it as a bridge, not the default deployment.

```python
from asgiref.wsgi import WsgiToAsgi

asgi_app = WsgiToAsgi(app)
```

## 108: How do you choose between threads, processes and gevent for Gunicorn?

Use several worker processes for CPU-bound work, since the GIL limits threads in CPython. Use threads (`--threads`) for I/O-heavy apps that spend time waiting on databases and APIs. Gevent or other async workers suit many open connections, but they need code that does not block the event loop. Measure with real traffic before you pick one.

## 109: Why is the Flask development server unsafe for production?

The built-in server is a single-purpose tool built on Werkzeug. It is not hardened against malformed requests, does not manage worker pools well and runs the interactive debugger when debug mode is on. Use a WSGI server such as Gunicorn or uWSGI in production.

## 110: What is the Werkzeug debugger PIN and why does it matter?

When debug mode is on, the interactive console is protected by a PIN that Werkzeug derives from machine details. The PIN stops casual access, but it is not a real security boundary. Anyone who can read the machine's network or file details may guess it, so never expose a debug server to the internet.

## 111: What is server-side template injection in Flask?

It happens when user input becomes part of a template string, for example by building it with an f-string and passing it to `render_template_string()`. The attacker can run template expressions and, in some cases, reach Python objects. Pass user input as a variable, never as part of the template source.

```python
# Unsafe: user input becomes template code
render_template_string(f"<h1>Hello {name}</h1>")

# Safe: user input is data
render_template_string("<h1>Hello {{ name }}</h1>", name=name)
```

## 112: How do you prevent path traversal when serving files?

Use `send_from_directory()` instead of joining paths yourself. It checks that the resolved file stays inside the directory. If you build the path manually, pass user input through `secure_filename()` and confirm the final path starts with the base directory.

## 113: How does Flask protect session data?

The session is a cookie signed with HMAC using `SECRET_KEY` through `itsdangerous`. The signature stops tampering, but the contents are only signed, not encrypted, so the cookie is readable by the user. Never store secrets such as API tokens in the session.

## 114: How do you rotate the secret key without logging out all users?

Set the new key in `SECRET_KEY` and put the old key in `SECRET_KEY_FALLBACKS`. Flask signs new cookies with the first key and accepts cookies signed by any key in the list. Remove the old key after the old cookies have expired. This setting is available in the 3.1 line.

```python
app.config["SECRET_KEY"] = os.environ["SECRET_KEY"]
app.config["SECRET_KEY_FALLBACKS"] = [os.environ["OLD_SECRET_KEY"]]
```

## 115: What is the risk of an open redirect and how do you prevent it?

An open redirect happens when the app sends users to a URL taken from user input, such as a `next` parameter, without checking it. Attackers use it in phishing links. Accept only relative paths that start with a single slash and that have no scheme or host, or compare the host with a fixed allow list.

## 116: How do you protect a Flask app against SQL injection?

Use parameterized queries through SQLAlchemy's query builder or bound parameters in `text()`. Never build SQL with f-strings or string concatenation. The ORM and bound parameters keep user input as data, not as SQL.

## 117: How should you handle sensitive data in logs?

Do not log request bodies, headers such as `Authorization`, passwords or tokens. Add a logging filter that redacts known keys, and log the request ID so you can trace an event without storing the payload. Treat logs as a place where data can leak.

## 118: How do you design a Flask app for horizontal scaling?

Keep the web process stateless. Store sessions in a shared place such as Redis or in signed cookies, keep uploads in object storage, and move background work to a queue. Put a load balancer in front, and make sure each instance reads the same config and secrets.

## 119: What is the N+1 query problem in a Flask app with SQLAlchemy?

It happens when a list view loads one row, then runs one more query for each related row, such as loading each author of 50 posts separately. Fix it by eager loading with `selectinload()` or `joinedload()` in the query. Check the SQL log in development to spot the pattern.

## 120: How do you manage database connections in Gunicorn with many workers?

Each worker process has its own connection pool. Multiply the pool size by the number of workers and threads, and compare the total with the database's connection limit. Use a pooler such as PgBouncer when the total gets too large, and keep the pool size small per process.

## 121: How do you add HTTP caching headers to a view?

Set `Cache-Control` and `ETag` or `Last-Modified` on the response. Use `response.add_etag()` and `response.make_conditional(request)` to return 304 Not Modified when the client already has the latest version. This saves bandwidth without a server-side cache.

## 122: How do you structure a large app so that extensions do not cause circular imports?

Create extension objects in a separate module, such as `extensions.py`, with no app. Import them in models, views and the factory, and call `init_app()` inside `create_app()`. Views should import blueprints, not the app, and only the factory should know which app it builds.

## 123: How do you customize the JSON output of Flask?

Set `app.json` to a subclass of `DefaultJSONProvider`. Override `default()` to handle types such as dates or custom models. Flask 2.2 replaced the old `json_encoder` setting with this provider interface.

```python
from datetime import date
from flask.json.provider import DefaultJSONProvider


class AppJSONProvider(DefaultJSONProvider):
    @staticmethod
    def default(obj):
        if isinstance(obj, date):
            return obj.isoformat()
        return DefaultJSONProvider.default(obj)


app.json = AppJSONProvider(app)
```

## 124: How do you customize the request or response class?

Subclass `flask.Request` or `flask.Response`, then set the `request_class` or `response_class` attribute on the app. Use this for defaults such as a custom JSON parser or a response header on every reply. Keep such changes small, because other extensions depend on the base classes.

## 125: What is a signal in Flask and when do you use one?

Signals are events such as `request_started`, `request_finished` and `template_rendered`, provided through the `flask.signals` module with the `blinker` package. You connect a function with `signal.connect()`. Use them for metrics and audit logs without editing the core request code.

## 126: How do you test a Flask app that uses a database without slowing down the suite?

Use a fast database engine for tests, such as SQLite in memory, or a real database started in a container for tests that depend on its behavior. Create tables once per session, wrap each test in a transaction, and roll it back at the end. This keeps each test isolated without recreating the schema every time.

## 127: How do you test a view that depends on an extension such as Flask-Login?

Create the test app with the same extensions, log a test user in with the test client, and check that protected routes return 200 for the user and 302 or 401 for anonymous requests. Keep the login helper in a fixture so each test reuses it.

## 128: How do you write a test for the error handler behavior in production mode?

Set `PROPAGATE_EXCEPTIONS` to `False` or leave `TESTING` off in a separate test config. Then request a route that raises an error and check that the handler returns the JSON error body and the right status code. Testing only in debug mode can hide differences in error output.

## 129: How would you migrate a Flask 2.x app to Flask 3.x?

Read the changelog for each major version and fix the removed APIs first. Flask 2.3 removed `before_first_request`, and Flask 3.0 removed `Markup` and `escape` from the `flask` namespace, so import them from `markupsafe`. Then run the test suite on Python 3.9 or newer, and check that deprecation warnings are gone before you deploy.

## 130: How do blueprint error handlers differ from app error handlers?

A plain `@bp.errorhandler()` only handles errors raised by views in that blueprint. Its `@bp.app_errorhandler()` counterpart registers the handler for the whole app, so it also covers routes outside the blueprint. Use the app-wide form for shared JSON error shapes, and the blueprint form when an API version needs its own error format.

## 131: How do you design an API for file uploads that may be large?

Set `MAX_CONTENT_LENGTH` to a sensible limit, check the file type and size before saving, and store the file under a generated name, not the user's name. Stream large files to object storage with presigned URLs when possible, so the web worker does not hold the file in memory. Return a 202 response and process the file in a background job if the work is slow.

## 132: How do you stream a large upload without loading it into memory?

Werkzeug spools large multipart uploads to temporary files on disk instead of keeping them all in memory. For raw streams, read `request.stream` in chunks. Avoid calling `request.get_data()` on large bodies because it loads everything into memory.

## 133: How do you debug a 500 error that only happens in production?

Check the logs for the traceback, which `app.logger.exception()` writes when you log in the error handler. Reproduce the request with the same payload and config in a staging environment. Look for differences such as the environment variables, the database version and the proxy headers, and add a request ID to the logs so you can match a user report to one trace.

## 134: How do you add tracing to a Flask app?

Use OpenTelemetry's Flask instrumentation package, which wraps the app and creates a span for each request. Add exporters for your tracing backend and attach the database and HTTP client instrumentation too. Traces show slow steps, which helps you find the bottleneck faster than logs alone.

## 135: How do you implement health checks for a Flask service?

Add a `/healthz` route that returns 200 when the process is alive, without touching external services. Add a separate `/readyz` route that checks the database or cache, and returns 503 when a dependency is down. Load balancers should use the readiness check to decide when to send traffic.

## 136: How do you handle graceful shutdown in a Flask service?

Gunicorn handles `SIGTERM` by stopping new connections and letting in-flight requests finish within the graceful timeout. Set `--graceful-timeout` to a value that covers your slowest request. Close database pools and background connections in your shutdown hooks so restarts do not leak connections.

## 137: How do you use DispatcherMiddleware to mount a Flask app under a path?

Use Werkzeug's `DispatcherMiddleware` to serve several WSGI apps under different path prefixes in one process. Pass a dict that maps each prefix to its app. This is useful when you migrate part of a site to a new app but keep the old one at the same domain.

```python
from werkzeug.middleware.dispatcher import DispatcherMiddleware

application = DispatcherMiddleware(
    old_app,
    {"/api": new_app},
)
```

## 138: How do you make a Flask app idempotent for POST requests?

Accept an `Idempotency-Key` header from the client, store the key with the response in a table or Redis with an expiry, and return the stored response when the same key arrives again. This protects payment and order endpoints from duplicate submissions caused by retries.

## 139: How do you handle a database transaction that spans several writes?

Make the writes in one unit of work, commit once at the end of the view, and roll back on error. Flask-SQLAlchemy removes the session at teardown, which discards uncommitted changes, but you should still wrap risky steps in `try`/`except` and call `db.session.rollback()` explicitly before you return an error response.

## 140: How do you protect a Flask app from brute force logins?

Combine rate limits on the login route per IP address and per account, use a delay or lockout after repeated failures, and log failed attempts. Use the same error message for unknown users and wrong passwords so attackers cannot find valid accounts. Add multi-factor authentication for sensitive accounts.

## 141: What are the trade-offs between Flask and FastAPI for a new API?

Flask has a larger ecosystem of mature extensions, a simpler mental model and a sync-first design that fits classic database code. FastAPI gives you typed request validation, automatic OpenAPI docs and native async. Choose Flask when your team knows it, your app is mostly synchronous and you want stable extensions, and choose FastAPI when you need built-in validation and high concurrency.

## 142: How do you structure a Flask app with multiple API versions?

Create one blueprint per version, such as `api_v1` and `api_v2`, with a shared service layer underneath. Mount each blueprint under its prefix, and keep old versions alive until clients stop using them. Document the deprecation dates and return a `Deprecation` or `Sunset` header on old routes.

## 143: How do you safely run a Flask app inside a Docker container?

Use a slim base image, install dependencies from a pinned `requirements.txt`, and run as a non-root user. Start Gunicorn in the container, not `flask run`, and read secrets from the environment or a secret manager. Add a `HEALTHCHECK` that calls the readiness route.

## 144: How do you handle time zones in a Flask app?

Store timestamps in UTC, using `datetime.now(timezone.utc)` rather than naive datetimes. Convert to the user's time zone only when you render the value, using the zone stored in the user's profile. Naive datetimes cause bugs when the server and the user are in different zones.

## 145: What is the role of the WSGI environ dictionary and when would you use it?

`request.environ` is the raw WSGI environment dictionary, with keys such as `REMOTE_ADDR`, `REQUEST_METHOD` and `wsgi.input`. Use it for low-level tasks such as reading a header that Flask does not expose, or writing middleware. Prefer the higher-level `request` attributes in normal view code.

## 146: How do you write a custom WSGI middleware for Flask?

Write a class with a `__call__(self, environ, start_response)` method, wrap it around `app.wsgi_app`, and return the response iterable. Middleware runs before Flask routing, so it sees every request, including those that Flask would reject. Use it for cross-cutting work such as request IDs or IP filtering.

## 147: How do you test performance of a Flask endpoint?

Use a load tool such as `k6`, `locust` or `wrk` against a staging deployment with production-like data and the same Gunicorn settings. Measure latency percentiles, not just averages, and watch database query counts and connection pool usage. Profile slow routes with a tool such as `cProfile` or `py-spy` to find the actual cost.

## 148: How would you design a rate limit that works across several Gunicorn workers?

Store the counters in a shared backend such as Redis, not in process memory. Each worker then checks the same counter, so the limit holds across the whole deployment. Use a sliding window or token bucket, and fail open or closed on Redis outages depending on how risky the endpoint is.

## 149: How do you handle secrets rotation for database credentials in Flask?

Load the credentials from a secret manager at startup and refresh the connection pool when the secret changes. Support two credentials during the rotation window so old connections still work. Avoid hard-coding passwords in config files, and never print them in logs.

## 150: Describe how you would debug a memory leak in a long-running Flask worker.

First, confirm the growth with metrics such as resident memory per worker over time. Set `max_requests` in Gunicorn to recycle workers as a short-term fix. Then profile with `tracemalloc` or `objgraph` in a staging worker under load, and look for growing caches, global lists, large session objects or unclosed file handles and database sessions that stay referenced after each request.
