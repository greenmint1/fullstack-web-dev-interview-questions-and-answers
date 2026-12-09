# Django Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Django 6.1, the current feature release (August 2026), and point out where older Django versions differ. Code examples use Python 3.12 or newer.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Django?](#1-what-is-django)
- [2: What does MTV stand for in Django?](#2-what-does-mtv-stand-for-in-django)
- [3: What is the difference between a Django project and a Django app?](#3-what-is-the-difference-between-a-django-project-and-a-django-app)
- [4: How do you create a new Django project and app?](#4-how-do-you-create-a-new-django-project-and-app)
- [5: What is manage.py used for?](#5-what-is-managepy-used-for)
- [6: What does the runserver command do?](#6-what-does-the-runserver-command-do)
- [7: What is settings.py?](#7-what-is-settingspy)
- [8: What is urls.py used for?](#8-what-is-urlspy-used-for)
- [9: How do you define a simple URL route?](#9-how-do-you-define-a-simple-url-route)
- [10: What is a path converter?](#10-what-is-a-path-converter)
- [11: What is a view in Django?](#11-what-is-a-view-in-django)
- [12: What is a function-based view?](#12-what-is-a-function-based-view)
- [13: What is a class-based view?](#13-what-is-a-class-based-view)
- [14: How do you return a rendered template from a view?](#14-how-do-you-return-a-rendered-template-from-a-view)
- [15: What is a model in Django?](#15-what-is-a-model-in-django)
- [16: How do you define a model?](#16-how-do-you-define-a-model)
- [17: What is a migration?](#17-what-is-a-migration)
- [18: What are the commands to create and apply migrations?](#18-what-are-the-commands-to-create-and-apply-migrations)
- [19: What is the ORM?](#19-what-is-the-orm)
- [20: How do you get all rows from a model?](#20-how-do-you-get-all-rows-from-a-model)
- [21: What is the difference between filter() and get()?](#21-what-is-the-difference-between-filter-and-get)
- [22: What are field lookups?](#22-what-are-field-lookups)
- [23: What is a QuerySet, and is it lazy?](#23-what-is-a-queryset-and-is-it-lazy)
- [24: How do you sort query results?](#24-how-do-you-sort-query-results)
- [25: How do you create, update and delete a row?](#25-how-do-you-create-update-and-delete-a-row)
- [26: What is the Django admin?](#26-what-is-the-django-admin)
- [27: How do you register a model with the admin?](#27-how-do-you-register-a-model-with-the-admin)
- [28: How do you create an admin user?](#28-how-do-you-create-an-admin-user)
- [29: What is a template in Django?](#29-what-is-a-template-in-django)
- [30: What is the difference between a template variable and a template tag?](#30-what-is-the-difference-between-a-template-variable-and-a-template-tag)
- [31: What are some common template tags?](#31-what-are-some-common-template-tags)
- [32: How does template inheritance work?](#32-how-does-template-inheritance-work)
- [33: What is the difference between a template filter and a template tag?](#33-what-is-the-difference-between-a-template-filter-and-a-template-tag)
- [34: How do you link to another page in a template?](#34-how-do-you-link-to-another-page-in-a-template)
- [35: What are static files, and how do you reference them?](#35-what-are-static-files-and-how-do-you-reference-them)
- [36: What does collectstatic do?](#36-what-does-collectstatic-do)
- [37: What is CSRF, and how does Django protect against it?](#37-what-is-csrf-and-how-does-django-protect-against-it)
- [38: What is a Django form?](#38-what-is-a-django-form)
- [39: What is a ModelForm?](#39-what-is-a-modelform)
- [40: How do you handle a form in a view?](#40-how-do-you-handle-a-form-in-a-view)
- [41: What is the request-response cycle in Django?](#41-what-is-the-request-response-cycle-in-django)
- [42: What is middleware?](#42-what-is-middleware)
- [43: What is the difference between HttpResponse and JsonResponse?](#43-what-is-the-difference-between-httpresponse-and-jsonresponse)
- [44: How do you get data from a GET or POST request?](#44-how-do-you-get-data-from-a-get-or-post-request)
- [45: What is the Django session?](#45-what-is-the-django-session)
- [46: How do you check whether a user is logged in?](#46-how-do-you-check-whether-a-user-is-logged-in)
- [47: What is the django.contrib.auth app?](#47-what-is-the-djangocontribauth-app)
- [48: What is get_object_or_404 used for?](#48-what-is-get_object_or_404-used-for)
- [49: What is the purpose of DEBUG and ALLOWED_HOSTS?](#49-what-is-the-purpose-of-debug-and-allowed_hosts)
- [50: How does Django connect to a database?](#50-how-does-django-connect-to-a-database)

### Moderate Questions (51-100)

- [51: How do you filter across related models?](#51-how-do-you-filter-across-related-models)
- [52: What is the difference between select_related and prefetch_related?](#52-what-is-the-difference-between-select_related-and-prefetch_related)
- [53: What is the N+1 query problem?](#53-what-is-the-n1-query-problem)
- [54: What is the difference between a ForeignKey, a OneToOneField and a ManyToManyField?](#54-what-is-the-difference-between-a-foreignkey-a-onetoonefield-and-a-manytomanyfield)
- [55: What does on_delete do?](#55-what-does-on_delete-do)
- [56: What is the difference between CASCADE and DB_CASCADE?](#56-what-is-the-difference-between-cascade-and-db_cascade)
- [57: How do you add a custom method to a model?](#57-how-do-you-add-a-custom-method-to-a-model)
- [58: What is a custom manager or a custom QuerySet?](#58-what-is-a-custom-manager-or-a-custom-queryset)
- [59: What are Meta options in a model?](#59-what-are-meta-options-in-a-model)
- [60: What is the difference between blank and null on a field?](#60-what-is-the-difference-between-blank-and-null-on-a-field)
- [61: How do you add an index to a field?](#61-how-do-you-add-an-index-to-a-field)
- [62: What is a QuerySet aggregate?](#62-what-is-a-queryset-aggregate)
- [63: What is the difference between aggregate and annotate?](#63-what-is-the-difference-between-aggregate-and-annotate)
- [64: What are F expressions?](#64-what-are-f-expressions)
- [65: What are Q objects used for?](#65-what-are-q-objects-used-for)
- [66: What is the difference between a model's save and a QuerySet's update?](#66-what-is-the-difference-between-a-models-save-and-a-querysets-update)
- [67: How do you use transactions?](#67-how-do-you-use-transactions)
- [68: What is bulk_create and what are its limits?](#68-what-is-bulk_create-and-what-are-its-limits)
- [69: How do you write a custom template tag?](#69-how-do-you-write-a-custom-template-tag)
- [70: What is a context processor?](#70-what-is-a-context-processor)
- [71: What are signals in Django?](#71-what-are-signals-in-django)
- [72: How do you run code after a transaction commits?](#72-how-do-you-run-code-after-a-transaction-commits)
- [73: How do you write a class-based view that handles a form?](#73-how-do-you-write-a-class-based-view-that-handles-a-form)
- [74: What is the difference between reverse and reverse_lazy?](#74-what-is-the-difference-between-reverse-and-reverse_lazy)
- [75: How do you restrict a class-based view to logged-in users?](#75-how-do-you-restrict-a-class-based-view-to-logged-in-users)
- [76: How do you check permissions in Django?](#76-how-do-you-check-permissions-in-django)
- [77: How do you handle file uploads?](#77-how-do-you-handle-file-uploads)
- [78: What are the STORAGES and MEDIA settings?](#78-what-are-the-storages-and-media-settings)
- [79: How do you paginate a list of results?](#79-how-do-you-paginate-a-list-of-results)
- [80: What is the messages framework?](#80-what-is-the-messages-framework)
- [81: How do you write a unit test for a view?](#81-how-do-you-write-a-unit-test-for-a-view)
- [82: What is the difference between TestCase and TransactionTestCase?](#82-what-is-the-difference-between-testcase-and-transactiontestcase)
- [83: How do you run tests?](#83-how-do-you-run-tests)
- [84: What are fixtures?](#84-what-are-fixtures)
- [85: How do you call the ORM from a shell?](#85-how-do-you-call-the-orm-from-a-shell)
- [86: What are middleware hooks for async?](#86-what-are-middleware-hooks-for-async)
- [87: How do you write an async view?](#87-how-do-you-write-an-async-view)
- [88: Can you call the ORM directly inside an async view?](#88-can-you-call-the-orm-directly-inside-an-async-view)
- [89: What is the Django Tasks framework?](#89-what-is-the-django-tasks-framework)
- [90: What are template partials?](#90-what-are-template-partials)
- [91: How do you send email in Django?](#91-how-do-you-send-email-in-django)
- [92: What changed with email settings in Django 6.1?](#92-what-changed-with-email-settings-in-django-61)
- [93: How do you cache a view or a template fragment?](#93-how-do-you-cache-a-view-or-a-template-fragment)
- [94: What cache backends does Django include?](#94-what-cache-backends-does-django-include)
- [95: How do you store and reuse computed data with the low-level cache API?](#95-how-do-you-store-and-reuse-computed-data-with-the-low-level-cache-api)
- [96: What are the common reasons a migration fails?](#96-what-are-the-common-reasons-a-migration-fails)
- [97: What is a data migration?](#97-what-is-a-data-migration)
- [98: How do you squash migrations?](#98-how-do-you-squash-migrations)
- [99: What does the --fake option do in migrate?](#99-what-does-the---fake-option-do-in-migrate)
- [100: How do you add a custom field to a model?](#100-how-do-you-add-a-custom-field-to-a-model)

### Advanced Questions (101-150)

- [101: How does Django's request handling differ between WSGI and ASGI?](#101-how-does-djangos-request-handling-differ-between-wsgi-and-asgi)
- [102: How does Django decide whether a view is sync or async?](#102-how-does-django-decide-whether-a-view-is-sync-or-async)
- [103: How does the ORM avoid running a query twice?](#103-how-does-the-orm-avoid-running-a-query-twice)
- [104: What is the difference between QuerySet.iterator() and iterating a QuerySet?](#104-what-is-the-difference-between-querysetiterator-and-iterating-a-queryset)
- [105: How does Django handle database connections per request?](#105-how-does-django-handle-database-connections-per-request)
- [106: What does select_for_update do, and when would you use it?](#106-what-does-select_for_update-do-and-when-would-you-use-it)
- [107: What is the isolation level behavior with Django transactions?](#107-what-is-the-isolation-level-behavior-with-django-transactions)
- [108: How do you protect against race conditions in a unique field?](#108-how-do-you-protect-against-race-conditions-in-a-unique-field)
- [109: How does Django's ORM build SQL from a QuerySet?](#109-how-does-djangos-orm-build-sql-from-a-queryset)
- [110: What is a database router?](#110-what-is-a-database-router)
- [111: How do you use a read replica?](#111-how-do-you-use-a-read-replica)
- [112: How do you run a raw SQL query safely?](#112-how-do-you-run-a-raw-sql-query-safely)
- [113: How does Django protect against SQL injection in the ORM?](#113-how-does-django-protect-against-sql-injection-in-the-orm)
- [114: How does the CSRF protection work internally?](#114-how-does-the-csrf-protection-work-internally)
- [115: What are the main security settings for production?](#115-what-are-the-main-security-settings-for-production)
- [116: What is Django's Content Security Policy support?](#116-what-is-djangos-content-security-policy-support)
- [117: How do you prevent clickjacking?](#117-how-do-you-prevent-clickjacking)
- [118: How do you design a custom authentication backend?](#118-how-do-you-design-a-custom-authentication-backend)
- [119: How do you implement token-based auth in a Django API?](#119-how-do-you-implement-token-based-auth-in-a-django-api)
- [120: How does the admin site decide what a user can see?](#120-how-does-the-admin-site-decide-what-a-user-can-see)
- [121: How does the session backend work and how do you scale it?](#121-how-does-the-session-backend-work-and-how-do-you-scale-it)
- [122: What is the difference between a process model and a worker model in production?](#122-what-is-the-difference-between-a-process-model-and-a-worker-model-in-production)
- [123: How do you handle long-running work?](#123-how-do-you-handle-long-running-work)
- [124: How do you scale a Django app horizontally?](#124-how-do-you-scale-a-django-app-horizontally)
- [125: How do you find the cause of slow Django views?](#125-how-do-you-find-the-cause-of-slow-django-views)
- [126: What is the difference between a transaction and a savepoint?](#126-what-is-the-difference-between-a-transaction-and-a-savepoint)
- [127: How do you test code that uses on_commit?](#127-how-do-you-test-code-that-uses-on_commit)
- [128: How do you mock an external API call in a test?](#128-how-do-you-mock-an-external-api-call-in-a-test)
- [129: How do you write a custom management command?](#129-how-do-you-write-a-custom-management-command)
- [130: How does the URL resolver work?](#130-how-does-the-url-resolver-work)
- [131: How do you version a Django API?](#131-how-do-you-version-a-django-api)
- [132: What is the difference between a model's clean() and a form's clean()?](#132-what-is-the-difference-between-a-models-clean-and-a-forms-clean)
- [133: What is the proper way to store money?](#133-what-is-the-proper-way-to-store-money)
- [134: How do you add full text search?](#134-how-do-you-add-full-text-search)
- [135: What are generated fields?](#135-what-are-generated-fields)
- [136: What is the difference between Django's JSONField and a separate table?](#136-what-is-the-difference-between-djangos-jsonfield-and-a-separate-table)
- [137: How do you implement soft delete?](#137-how-do-you-implement-soft-delete)
- [138: What is the difference between select_related and a manual join in production?](#138-what-is-the-difference-between-select_related-and-a-manual-join-in-production)
- [139: How do database functions and expressions fit together?](#139-how-do-database-functions-and-expressions-fit-together)
- [140: How do you run Django with Docker in production?](#140-how-do-you-run-django-with-docker-in-production)
- [141: How do you rotate the SECRET_KEY without logging out everyone?](#141-how-do-you-rotate-the-secret_key-without-logging-out-everyone)
- [142: How does Django handle time zones?](#142-how-does-django-handle-time-zones)
- [143: What are the trade-offs of using Django's async ORM with threads?](#143-what-are-the-trade-offs-of-using-djangos-async-orm-with-threads)
- [144: How do you design a multi-tenant Django app?](#144-how-do-you-design-a-multi-tenant-django-app)
- [145: How do you handle a slow migration on a large table?](#145-how-do-you-handle-a-slow-migration-on-a-large-table)
- [146: What is the difference between a model's default and a database default?](#146-what-is-the-difference-between-a-models-default-and-a-database-default)
- [147: How do you handle a Django upgrade across major versions?](#147-how-do-you-handle-a-django-upgrade-across-major-versions)
- [148: How do you design a secure file download endpoint?](#148-how-do-you-design-a-secure-file-download-endpoint)
- [149: How would you debug a production issue where requests intermittently return 500 errors?](#149-how-would-you-debug-a-production-issue-where-requests-intermittently-return-500-errors)
- [150: How do you decide between a Django view, a background task and a separate service?](#150-how-do-you-decide-between-a-django-view-a-background-task-and-a-separate-service)

---

# Easy Questions (1-50)

## 1: What is Django?

Django is a free, open source web framework written in Python. It follows the "batteries included" idea, so you get an ORM, an admin site, a form system, authentication, sessions, a template engine and a security layer in one package. It was designed to help developers build sites quickly without reinventing the common parts.

## 2: What does MTV stand for in Django?

MTV stands for Model, Template and View. The model describes your data and talks to the database, the template handles how the page looks, and the view holds the logic that takes a request and returns a response. Django calls the controller part of MVC the "view" and the view part the "template".

## 3: What is the difference between a Django project and a Django app?

A project is the whole website, with one settings module and one root URL configuration. An app is a self-contained piece of functionality, such as a blog, a payments module or a user profile feature. A project lists its apps in the `INSTALLED_APPS` setting, and one app can be reused in several projects.

## 4: How do you create a new Django project and app?

Install Django into a virtual environment, then run the two commands below. The first creates the project folder with `settings.py`, `urls.py`, `asgi.py` and `wsgi.py`. The second creates an app folder with starter files for models, views and tests.

```bash
python -m pip install django
django-admin startproject mysite
cd mysite
python manage.py startapp blog
```

## 5: What is manage.py used for?

`manage.py` is a thin wrapper around `django-admin` that also sets the correct settings module for your project. You use it to run the development server, create migrations, apply migrations, open a shell, create a superuser and run tests. For example, `python manage.py runserver` starts the local server.

## 6: What does the runserver command do?

`runserver` starts a lightweight development server on `127.0.0.1:8000` by default. It reloads the code when you change a file. It is only for development, because it is not built for speed, security or load. Production sites run Django behind a server such as Gunicorn or Uvicorn.

## 7: What is settings.py?

`settings.py` holds the configuration for the project. It sets things like `DEBUG`, `SECRET_KEY`, `ALLOWED_HOSTS`, the database, `INSTALLED_APPS`, `MIDDLEWARE`, `TEMPLATES` and static file locations. Django reads it once when the process starts, so you restart the server after changing it.

## 8: What is urls.py used for?

`urls.py` maps URL paths to view functions or classes. The root URL file is named by `ROOT_URLCONF` in the settings. Each app usually has its own `urls.py`, and the root file pulls them in with `include()`.

## 9: How do you define a simple URL route?

Use `path()` from `django.urls`. It takes a route string, a view, and an optional name that you can use to build the URL later.

```python
from django.urls import path
from blog import views

urlpatterns = [
    path("", views.post_list, name="post-list"),
    path("posts/<int:pk>/", views.post_detail, name="post-detail"),
]
```

## 10: What is a path converter?

A path converter captures a piece of the URL and passes it to the view as a keyword argument. The built-in converters are `str`, `int`, `slug`, `uuid` and `path`. In the example above, `<int:pk>` sends an integer named `pk` to `post_detail`. Django also has `re_path()` for regular expression routes, but `path()` is the usual choice.

## 11: What is a view in Django?

A view is a Python callable that takes an `HttpRequest` and returns an `HttpResponse`. It can be a plain function or a class. The view decides what data to load, what to do with it, and which template or response to send back.

## 12: What is a function-based view?

A function-based view is a plain function that receives the request as its first argument. It is the simplest way to write a view and is easy to read for small endpoints.

```python
from django.http import HttpResponse

def hello(request):
    return HttpResponse("Hello, world")
```

## 13: What is a class-based view?

A class-based view is a class that groups the code for each HTTP method into methods named after the method, such as `get` and `post`. Django provides generic class-based views such as `ListView`, `DetailView`, `CreateView` and `UpdateView` for common patterns. They save time, but a function-based view is often clearer for custom logic.

## 14: How do you return a rendered template from a view?

Use the `render()` shortcut from `django.shortcuts`. It loads the template, fills it with the context dictionary, and returns an `HttpResponse`.

```python
from django.shortcuts import render
from blog.models import Post

def post_list(request):
    posts = Post.objects.all()
    return render(request, "blog/post_list.html", {"posts": posts})
```

## 15: What is a model in Django?

A model is a Python class that describes one table in the database. Each attribute is a field, such as `CharField` or `DateTimeField`, and each instance of the class is one row. Django generates the SQL for you, so you rarely write it by hand.

## 16: How do you define a model?

Subclass `models.Model` and declare the fields. The example below defines a blog post with a title, a body, a creation time and a link to an author.

```python
from django.conf import settings
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    body = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    author = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)

    def __str__(self):
        return self.title
```

## 17: What is a migration?

A migration is a Python file that records a change to your models, such as adding a field or creating a table. Django creates them from your models and applies them to the database in order. This keeps the database schema in step with the code across developers and environments.

## 18: What are the commands to create and apply migrations?

Run `makemigrations` to create a migration file from changes in your models. Run `migrate` to apply all pending migrations to the database. Use `showmigrations` to see which ones have been applied.

```bash
python manage.py makemigrations blog
python manage.py migrate
```

## 19: What is the ORM?

The ORM (object-relational mapper) lets you query the database with Python instead of SQL. Each model has an `objects` manager that returns QuerySets. Django translates the Python calls into SQL for the database you configured, such as PostgreSQL, MySQL, MariaDB or SQLite.

## 20: How do you get all rows from a model?

Call `all()` on the model's manager. It returns a QuerySet, which is a lazy list of objects that Django loads when you iterate over it.

```python
posts = Post.objects.all()
for post in posts:
    print(post.title)
```

## 21: What is the difference between filter() and get()?

`filter()` returns a QuerySet with zero or more matching rows. `get()` returns exactly one object and raises `Model.DoesNotExist` when nothing matches, or `Model.MultipleObjectsReturned` when more than one matches. Use `filter()` for lists and `get()` only when you expect one row.

```python
published = Post.objects.filter(title__startswith="Django")
one_post = Post.objects.get(pk=5)
```

## 22: What are field lookups?

Field lookups are the suffixes you add to a field name with a double underscore. Examples include `__exact`, `__icontains`, `__gt`, `__lte`, `__in` and `__isnull`. They let you write conditions such as `Post.objects.filter(created_at__year=2026)`.

## 23: What is a QuerySet, and is it lazy?

A QuerySet is a collection of database queries that describes which rows you want. It is lazy, which means Django does not run the SQL until you evaluate it. Evaluation happens when you iterate, slice with a step, call `len()`, or convert it to a list or boolean.

## 24: How do you sort query results?

Use `order_by()`. A minus sign in front of the field name sorts in descending order.

```python
newest_first = Post.objects.order_by("-created_at")
```

## 25: How do you create, update and delete a row?

Create a row with `Model.objects.create(...)`, or build an instance and call `save()`. To update, change an attribute and call `save()`, or use `QuerySet.update()` to change many rows at once. To delete, call `delete()` on an instance or on a QuerySet.

```python
post = Post.objects.create(title="Hello", body="First post", author=user)
post.title = "Hello again"
post.save()
Post.objects.filter(title__startswith="Draft").delete()
```

## 26: What is the Django admin?

The Django admin is a ready-made back office for your models. You enable it by adding `django.contrib.admin` to `INSTALLED_APPS` and registering models in an `admin.py` file. It gives you a list, search, filters and edit forms without writing any views.

## 27: How do you register a model with the admin?

Import the model in the app's `admin.py` and call `admin.site.register()`. For more control, define a `ModelAdmin` class and pass it as the second argument, or use the `@admin.register` decorator.

```python
from django.contrib import admin
from .models import Post

@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = ("title", "created_at")
    search_fields = ("title",)
```

## 28: How do you create an admin user?

Run `createsuperuser`. It asks for a username, an email and a password, then saves the user with staff and superuser rights. You can also pass `--username` and `--email` on the command line, but the password is still asked for interactively.

```bash
python manage.py createsuperuser
```

## 29: What is a template in Django?

A template is an HTML file with placeholders and logic written in the Django Template Language (DTL). Variables use double curly braces, and tags use `{% %}`. The view supplies the values through a context dictionary.

## 30: What is the difference between a template variable and a template tag?

A variable such as `{{ post.title }}` prints a value. A tag such as `{% for post in posts %}` runs logic, like loops, conditions and inheritance. Filters change a value on its way out, and they are written with a pipe, such as `{{ post.title|upper }}`.

## 31: What are some common template tags?

The most used tags are `{% for %}`, `{% if %}`, `{% block %}`, `{% extends %}`, `{% include %}`, `{% url %}` and `{% csrf_token %}`. Each one covers a common page task, such as looping over a list or building a link from a URL name.

## 32: How does template inheritance work?

A child template uses `{% extends "base.html" %}` and fills in the `{% block %}` regions that the parent defines. Anything the child does not override shows the parent's default content. This keeps shared layout such as headers and footers in one file.

```html
<!-- base.html -->
<title>{% block title %}My site{% endblock %}</title>
<main>{% block content %}{% endblock %}</main>
```

## 33: What is the difference between a template filter and a template tag?

A filter transforms a single value, like `|date` or `|default`, and you write it inside a variable. A tag can do much more, such as run loops, set variables or include other templates. Filters go inside `{{ }}` and tags go inside `{% %}`.

## 34: How do you link to another page in a template?

Use the `{% url %}` tag with the URL name. Django builds the path from the route, so the link still works if the route changes.

```html
<a href="{% url 'post-detail' post.pk %}">{{ post.title }}</a>
```

## 35: What are static files, and how do you reference them?

Static files are CSS, JavaScript and images that do not change per request. Put them in an app's `static/` folder, then load them in a template with `{% load static %}` and `{% static 'css/site.css' %}`. The `STATIC_URL` setting controls the base URL.

## 36: What does collectstatic do?

`collectstatic` gathers the static files from every app and the `STATIC_ROOT` folder into one location. A production web server or CDN serves that folder, because Django's dev server does not serve static files when `DEBUG` is off.

```bash
python manage.py collectstatic
```

## 37: What is CSRF, and how does Django protect against it?

CSRF (cross-site request forgery) is an attack where another site makes a logged-in user's browser send a form to your site. Django blocks it by requiring a secret token in every unsafe request, such as a POST. You add `{% csrf_token %}` inside your HTML form, and the `CsrfViewMiddleware` checks the token.

## 38: What is a Django form?

A form is a class that describes input fields, their types and their validation rules. Django renders the fields as HTML, checks the posted data, and gives you clean Python values. You create one by subclassing `forms.Form`.

```python
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=100)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)
```

## 39: What is a ModelForm?

A ModelForm is a form that is built from a model. It creates fields that match the model's fields and can save the data straight to the database. You set the model and the fields in an inner `Meta` class.

```python
from django import forms
from .models import Post

class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ["title", "body"]
```

## 40: How do you handle a form in a view?

Check the request method. On a GET, show an empty form. On a POST, bind the form to `request.POST`, call `is_valid()`, and save if it passes. Redirect after a successful POST so a page refresh does not submit it again.

```python
from django.shortcuts import redirect, render
from .forms import PostForm

def create_post(request):
    if request.method == "POST":
        form = PostForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect("post-list")
    else:
        form = PostForm()
    return render(request, "blog/post_form.html", {"form": form})
```

## 41: What is the request-response cycle in Django?

The web server passes an HTTP request to Django through WSGI or ASGI. Django creates an `HttpRequest` object, runs it through the middleware, matches the URL to a view, and calls the view. The view returns an `HttpResponse`, and the middleware processes it on the way back.

## 42: What is middleware?

Middleware is a set of hooks that wrap every request and response. Each middleware class can change the request before the view runs, change the response after it, or stop the request early. Examples include the security middleware, session middleware and the CSRF middleware. They are listed in order in the `MIDDLEWARE` setting.

## 43: What is the difference between HttpResponse and JsonResponse?

`HttpResponse` returns any content you give it, usually HTML or plain text. `JsonResponse` takes a Python dictionary, converts it to JSON, and sets the `Content-Type` header to `application/json`. It is the usual choice for simple JSON APIs.

```python
from django.http import JsonResponse

def status(request):
    return JsonResponse({"ok": True, "version": "6.1"})
```

## 44: How do you get data from a GET or POST request?

Use `request.GET` for query string values and `request.POST` for form data. Both behave like dictionaries. Use `.get()` with a default to avoid a `KeyError` when a value is missing.

```python
search = request.GET.get("q", "")
```

## 45: What is the Django session?

A session stores data about a visitor between requests, such as the logged-in user ID or a shopping cart. Django stores the data on the server and sends the browser a cookie with the session ID. You read and write it through `request.session`, which acts like a dictionary.

## 46: How do you check whether a user is logged in?

Check `request.user.is_authenticated`, which is `True` for a logged-in user and `False` for an anonymous one. For whole views, the `login_required` decorator from `django.contrib.auth.decorators` sends anonymous users to the login page.

```python
from django.contrib.auth.decorators import login_required

@login_required
def dashboard(request):
    return render(request, "dashboard.html")
```

## 47: What is the django.contrib.auth app?

It is the built-in authentication system. It provides the `User` model, password hashing, login and logout views, permissions and groups. You can replace the user model with a custom one, but the choice is best made at the start of a project, before the first migration.

## 48: What is get_object_or_404 used for?

It fetches one object by the given lookup and raises `Http404` when nothing matches. This keeps a view short, because you do not need to write the `try` and `except` block yourself.

```python
from django.shortcuts import get_object_or_404

def post_detail(request, pk):
    post = get_object_or_404(Post, pk=pk)
    return render(request, "blog/post_detail.html", {"post": post})
```

## 49: What is the purpose of DEBUG and ALLOWED_HOSTS?

`DEBUG` turns on detailed error pages and extra logging. It must be `False` in production, because the error pages can show secrets and code. `ALLOWED_HOSTS` lists the host names that Django will answer. A request with a different host header is rejected, which protects against host header attacks.

## 50: How does Django connect to a database?

You set the connection details in the `DATABASES` setting. The default is SQLite, which needs no server. For production you usually switch to PostgreSQL or MySQL by changing the `ENGINE` and the connection values, and the ORM code stays the same.

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "mysite",
        "USER": "mysite_user",
        "PASSWORD": "change-me",
        "HOST": "localhost",
        "PORT": "5432",
    }
}
```

# Moderate Questions (51-100)

## 51: How do you filter across related models?

Use the double underscore to follow a relation in a lookup. The ORM turns it into a JOIN, so you do not need to write one by hand.

```python
Post.objects.filter(author__username="ada")
Post.objects.filter(comments__body__icontains="thanks").distinct()
```

Use `distinct()` when a join can return the same parent row more than once.

## 52: What is the difference between select_related and prefetch_related?

`select_related` follows single-valued relations (ForeignKey and OneToOneField) and fetches them with a SQL JOIN in the same query. `prefetch_related` handles many-valued relations (ManyToManyField and reverse ForeignKey) by running one extra query per relation and joining the results in Python. Both fix the N+1 query problem.

```python
posts = Post.objects.select_related("author").prefetch_related("tags")
```

## 53: What is the N+1 query problem?

It happens when you load a list of rows, then run one query per row to get a related object. A page with 100 posts and an author lookup for each post runs 101 queries. Fix it with `select_related` or `prefetch_related`, and check the number of queries with `django.test.utils.CaptureQueriesContext` or the Django Debug Toolbar.

## 54: What is the difference between a ForeignKey, a OneToOneField and a ManyToManyField?

A ForeignKey links many rows to one parent, such as many posts to one author. A OneToOneField links one row to exactly one other row, such as a user and a profile. A ManyToManyField links rows in both directions, such as posts and tags, and Django creates a join table for it.

## 55: What does on_delete do?

`on_delete` tells Django what to do with a row when the object it points to is deleted. `CASCADE` deletes the related rows, `PROTECT` blocks the delete with an error, `SET_NULL` sets the field to NULL, and `SET_DEFAULT` uses the field's default. In Django 6.1 you can also use `models.DB_CASCADE`, `models.DB_SET_NULL` and `models.DB_SET_DEFAULT`, which run the action in the database as a SQL `ON DELETE` clause.

## 56: What is the difference between CASCADE and DB_CASCADE?

`CASCADE` is handled by Django. It loads the related objects and deletes them one by one, which sends the `pre_delete` and `post_delete` signals. `DB_CASCADE` leaves the work to the database, so it is faster for large sets, but those signals are not sent for the deleted rows.

## 57: How do you add a custom method to a model?

Add a regular method to the model class. Put logic that belongs to one row there, so templates and views can call it. Keep queries that span many rows in a custom manager or a QuerySet method instead.

```python
class Post(models.Model):
    # fields omitted
    def is_recent(self):
        return (timezone.now() - self.created_at).days < 7
```

## 58: What is a custom manager or a custom QuerySet?

A custom QuerySet subclass holds chainable filters, such as `published()`. A custom manager exposes that QuerySet, and you can also add manager-only methods. Use `QuerySet.as_manager()` for the simple case.

```python
class PostQuerySet(models.QuerySet):
    def published(self):
        return self.filter(published=True)

class Post(models.Model):
    published = models.BooleanField(default=False)
    objects = PostQuerySet.as_manager()

# Post.objects.published().order_by("-created_at")
```

## 59: What are Meta options in a model?

The inner `Meta` class sets options for the model, such as `ordering`, `verbose_name`, `indexes`, `constraints` and `db_table`. It does not add a field. Use `constraints` for database rules such as `UniqueConstraint`, because they are enforced in the database.

## 60: What is the difference between blank and null on a field?

`null=True` allows the database column to store NULL. `blank=True` allows the form validation to accept an empty value. For text fields, Django's convention is to use `blank=True` without `null=True`, and store an empty string instead of NULL.

## 61: How do you add an index to a field?

Use `db_index=True` on a field for a single-column index, or add an `Index` object in `Meta.indexes` for multi-column or conditional indexes. Indexes speed up reads but add cost to writes, so only add the ones your queries need.

```python
class Post(models.Model):
    slug = models.SlugField(db_index=True)

    class Meta:
        indexes = [models.Index(fields=["author", "created_at"])]
```

## 62: What is a QuerySet aggregate?

An aggregate computes one value over a set of rows, such as `Count`, `Sum`, `Avg`, `Min` or `Max`. Call `aggregate()` to get a single dictionary, or `annotate()` to add a computed value to each row.

```python
from django.db.models import Count

total = Post.objects.aggregate(total=Count("id"))
authors = Author.objects.annotate(post_count=Count("post"))
```

## 63: What is the difference between aggregate and annotate?

`aggregate()` returns one dictionary for the whole QuerySet, such as `{"total": 42}`. `annotate()` returns a QuerySet where each object has an extra attribute, such as the number of comments on each post. Use `annotate()` when you need the value per row.

## 64: What are F expressions?

An `F` expression refers to a field's value in the database, not a value loaded into Python. It is useful for updates that must not race with other requests.

```python
from django.db.models import F

Product.objects.filter(pk=7).update(stock=F("stock") - 1)
```

## 65: What are Q objects used for?

`Q` objects combine conditions with `&` (AND), `|` (OR) and `~` (NOT). Use them when a plain keyword filter cannot express the condition.

```python
from django.db.models import Q

Post.objects.filter(Q(title__icontains="django") | Q(body__icontains="django"))
```

## 66: What is the difference between a model's save and a QuerySet's update?

`save()` loads the object, writes all of its fields, and runs the `save()` method and the signals. `QuerySet.update()` runs one SQL UPDATE for the matching rows and skips `save()` and the signals. Use `update()` for bulk changes where you do not need the hooks.

## 67: How do you use transactions?

Wrap the code in `transaction.atomic()`. Either every change inside the block commits, or none do. You can use it as a decorator or a context manager, and nested blocks use savepoints.

```python
from django.db import transaction

with transaction.atomic():
    order = Order.objects.create(user=user, total=total)
    OrderItem.objects.bulk_create(items)
```

## 68: What is bulk_create and what are its limits?

`bulk_create()` inserts many objects with fewer queries. It does not call `save()`, so custom save logic and signals are skipped, and primary keys are only set on some databases. Pass `batch_size` for very large lists.

## 69: How do you write a custom template tag?

Create a `templatetags` package inside an installed app, add a module with a `Library` instance, and register a function with a decorator. Load it in a template with `{% load %}`.

```python
# blog/templatetags/blog_extras.py
from django import template

register = template.Library()

@register.filter
def reading_time(text):
    words = len(text.split())
    return f"{max(1, words // 200)} min read"
```

```html
{% load blog_extras %}
<p>{{ post.body|reading_time }}</p>
```

## 70: What is a context processor?

A context processor is a function that returns a dictionary, and Django adds it to every template's context. Register it in `TEMPLATES[0]["OPTIONS"]["context_processors"]`. The built-in `request`, `user` and `messages` values come from context processors.

## 71: What are signals in Django?

Signals let one part of the code react to an event in another part, without a direct call. Examples include `pre_save`, `post_save`, `pre_delete` and `post_delete`. You connect a receiver function with the `@receiver` decorator. Use them sparingly, because they hide the flow of the code.

```python
from django.db.models.signals import post_save
from django.dispatch import receiver

@receiver(post_save, sender=Post)
def notify_editors(sender, instance, created, **kwargs):
    if created:
        ...
```

## 72: How do you run code after a transaction commits?

Use `transaction.on_commit()`. It runs the function only after the outer transaction commits, so a background job or a signal does not see rows that might roll back.

```python
transaction.on_commit(lambda: send_welcome_email.enqueue(user.pk))
```

## 73: How do you write a class-based view that handles a form?

Use `CreateView` or `UpdateView` and set `model`, `fields` or `form_class`, and `success_url`. The generic view handles the GET and POST flow for you.

```python
from django.urls import reverse_lazy
from django.views.generic import CreateView
from .models import Post

class PostCreate(CreateView):
    model = Post
    fields = ["title", "body"]
    template_name = "blog/post_form.html"
    success_url = reverse_lazy("post-list")
```

## 74: What is the difference between reverse and reverse_lazy?

`reverse()` returns the URL string right away, so it is used inside view functions. `reverse_lazy()` returns a lazy object that resolves the URL when it is first used. Use `reverse_lazy` in class attributes such as `success_url`, because the URL conf may not be loaded when the class is defined.

## 75: How do you restrict a class-based view to logged-in users?

Use the `LoginRequiredMixin` from `django.contrib.auth.mixins`. Put it first in the list of base classes, so it runs before the view code.

```python
from django.contrib.auth.mixins import LoginRequiredMixin
from django.views.generic import ListView

class MyPosts(LoginRequiredMixin, ListView):
    model = Post
    template_name = "blog/my_posts.html"

    def get_queryset(self):
        return Post.objects.filter(author=self.request.user)
```

## 76: How do you check permissions in Django?

Each model gets `add`, `change`, `delete` and `view` permissions. Check them with `user.has_perm("blog.change_post")`. For views, use `PermissionRequiredMixin` or the `permission_required` decorator. Groups let you assign the same set of permissions to many users.

## 77: How do you handle file uploads?

Add a `FileField` or `ImageField` to the model, which needs the Pillow package for images. In the view, pass `request.FILES` as well as `request.POST` to the form. The form saves the file to `MEDIA_ROOT`, or to the storage backend you set in `STORAGES`.

```python
def upload(request):
    form = AvatarForm(request.POST, request.FILES)
    if form.is_valid():
        form.save()
```

## 78: What are the STORAGES and MEDIA settings?

`MEDIA_URL` and `MEDIA_ROOT` control where user uploads are served and saved. Since Django 4.2, the `STORAGES` setting holds the storage backends for `default` and `staticfiles`. It replaced `DEFAULT_FILE_STORAGE` and `STATICFILES_STORAGE`, which were removed in Django 5.1.

## 79: How do you paginate a list of results?

Use the `Paginator` class, or the `ListView` with `paginate_by`. Pass the page number from the query string, and the paginator handles invalid numbers for you.

```python
from django.core.paginator import Paginator

def post_list(request):
    paginator = Paginator(Post.objects.order_by("-created_at"), 20)
    page = paginator.get_page(request.GET.get("page"))
    return render(request, "blog/post_list.html", {"page": page})
```

## 80: What is the messages framework?

The messages framework stores one-time messages, such as "Saved" or "Invalid password", and shows them on the next page. You call `messages.success(request, "Saved")` in a view, and the template loops over `messages`. It works through the session or cookies.

## 81: How do you write a unit test for a view?

Use the test client. Subclass `django.test.TestCase`, create the data in `setUp` or in a test, call `self.client.get()` or `self.client.post()`, and check the status code and the content.

```python
from django.test import TestCase
from django.urls import reverse

class PostListTests(TestCase):
    def test_list_returns_200(self):
        response = self.client.get(reverse("post-list"))
        self.assertEqual(response.status_code, 200)
```

## 82: What is the difference between TestCase and TransactionTestCase?

`TestCase` wraps each test in a transaction and rolls it back at the end, so tests are fast and isolated. `TransactionTestCase` commits for real and clears the tables after each test. Use it when the code under test depends on transaction behavior, such as `on_commit` callbacks or database-level locks.

## 83: How do you run tests?

Run `python manage.py test` to find and run every test module in the project. Pass an app label or a dotted path to run a subset, and add `--parallel` to split work across processes.

```bash
python manage.py test blog
python manage.py test blog.tests.PostListTests --parallel
```

## 84: What are fixtures?

Fixtures are files, usually JSON or YAML, that hold sample data to load into the database. Load them with `loaddata`, or set the `fixtures` attribute on a test class. For new projects, many teams write a data migration or a factory library such as `factory_boy` instead.

## 85: How do you call the ORM from a shell?

Run `python manage.py shell` to open a Python shell with your settings loaded. Use `shell_plus` from `django-extensions` if you want models imported for you. The shell is useful for checking queries before you put them in code.

## 86: What are middleware hooks for async?

Since Django 3.1, middleware can be sync, async or both. Django chooses the mode for you based on the view. Async views need async-capable middleware, or Django adapts the middleware and logs a warning.

## 87: How do you write an async view?

Define the view with `async def` and use the `a` prefixed ORM methods, such as `aget()`, `acreate()` and `asave()`. Run the server with ASGI, such as Uvicorn or Daphne, to get the full benefit.

```python
async def post_count(request):
    count = await Post.objects.acount()
    return JsonResponse({"count": count})
```

## 88: Can you call the ORM directly inside an async view?

No. Calling a sync ORM method from an async context raises `SynchronousOnlyOperation`. Use the `a` prefixed method, or wrap a sync call with `sync_to_async` from `asgiref.sync`.

## 89: What is the Django Tasks framework?

Django 6.0 added `django.tasks`, a standard way to define background work. You decorate a function with `@task`, then call `.enqueue()` to queue it. Django does not run a worker for you, so you still need a backend and a worker process, such as one built on Celery or Django Q2. The `immediate` backend runs tasks in the same process, which is useful in development.

```python
from django.tasks import task

@task
def send_welcome(user_id):
    ...

send_welcome.enqueue(user.pk)
```

## 90: What are template partials?

Template partials were added in Django 6.0. You define a reusable fragment with `{% partialdef name %}...{% endpartialdef %}`, and render it with `{% partial name %}`. They are useful for rendering one part of a page on its own, such as a row for an HTMX response, without splitting the template into a separate file.

```html
{% partialdef post_row %}
<li>{{ post.title }}</li>
{% endpartialdef %}

<ul>
  {% for post in posts %} {% partial post_row %} {% endfor %}
</ul>
```

## 91: How do you send email in Django?

Use `send_mail()` for a quick message, or the `EmailMessage` class for more control, such as attachments and HTML bodies. Set the `EMAIL_BACKEND` and SMTP settings for real delivery. In development, the console backend prints messages to the terminal.

```python
from django.core.mail import EmailMessage

msg = EmailMessage("Welcome", "Thanks for joining.", to=["ada@example.com"])
msg.send()
```

## 92: What changed with email settings in Django 6.1?

Django 6.1 added the `MAILERS` setting for several named email backends. You pick one with the `using` argument, or with `mail.mailers[alias]`. The old `EMAIL_BACKEND` and `EMAIL_*` settings still work, but they are deprecated and planned for removal, so new projects can start with `MAILERS`.

## 93: How do you cache a view or a template fragment?

Use the `cache_page` decorator for a whole view, or the `{% cache %}` tag for part of a template. Both use the cache set in `CACHES`. The cache backend can be local memory, a file, the database, Memcached or Redis.

```python
from django.views.decorators.cache import cache_page

@cache_page(60 * 15)
def post_list(request):
    ...
```

## 94: What cache backends does Django include?

Django ships with `LocMemCache`, `FileBasedCache`, `DatabaseCache` and `DummyCache`, plus a Memcached backend. For Redis you use a Redis backend from the Django core, which was added in Django 4.0, configured in `CACHES` with `BACKEND` set to `django.core.cache.backends.redis.RedisCache`.

## 95: How do you store and reuse computed data with the low-level cache API?

You do not need a separate Node.js library. Set the Redis cache in `CACHES` and use `cache.get()` and `cache.set()` with a timeout. The API works the same whichever backend is configured, so the code does not change when you switch.

```python
from django.core.cache import cache

def top_posts():
    posts = cache.get("top-posts")
    if posts is None:
        posts = list(Post.objects.order_by("-views")[:10])
        cache.set("top-posts", posts, timeout=300)
    return posts
```

## 96: What are the common reasons a migration fails?

The usual causes are a column that is NOT NULL added to a table with rows and no default, a rename done as a delete and add, and migrations that were edited after being applied to a shared database. Read the error, then write a migration with a default, or split the change into steps. Use `sqlmigrate` to see the SQL before you run it.

```bash
python manage.py sqlmigrate blog 0003
```

## 97: What is a data migration?

A data migration is a migration that changes rows, not the schema. You write it with `RunPython`, passing a function that receives the app registry, so you use the historical models rather than the current ones. Give it a reverse function so the migration can be undone.

```python
from django.db import migrations

def set_slugs(apps, schema_editor):
    Post = apps.get_model("blog", "Post")
    for post in Post.objects.all():
        post.slug = slugify(post.title)
        post.save(update_fields=["slug"])

class Migration(migrations.Migration):
    dependencies = [("blog", "0004_post_slug")]
    operations = [migrations.RunPython(set_slugs, migrations.RunPython.noop)]
```

## 98: How do you squash migrations?

Run `squashmigrations` with the app label and the last migration to keep. It creates one new migration that replaces the older ones. Use it when the migration history gets long, and only after every environment has applied the old ones, or the replacement will be skipped.

```bash
python manage.py squashmigrations blog 0010
```

## 99: What does the --fake option do in migrate?

`migrate --fake` marks migrations as applied without running their SQL. Use it when the database already has the changes, for example after you added a table by hand. Use it with care, because the migration history and the schema can then disagree.

## 100: How do you add a custom field to a model?

Subclass a field class, such as `models.CharField`, and override `from_db_value`, `to_python` or `get_prep_value` for conversion. Add `deconstruct()` only when you change the constructor arguments. The next `makemigrations` records the new field, so keep the class in an importable module.

```python
class UpperCaseField(models.CharField):
    def get_prep_value(self, value):
        value = super().get_prep_value(value)
        return value.upper() if value else value
```

# Advanced Questions (101-150)

## 101: How does Django's request handling differ between WSGI and ASGI?

WSGI is a synchronous interface, so each request ties up a worker thread or process until the response is sent. ASGI supports async code, long-lived connections such as WebSockets, and async views. Django supports both. You run `wsgi.py` with Gunicorn or `asgi.py` with Uvicorn or Daphne, and the code is the same in both cases.

## 102: How does Django decide whether a view is sync or async?

Django checks whether the view function is a coroutine function. An `async def` view runs on the event loop, and a regular `def` view runs in a thread. Middleware that is not async-capable is wrapped with an adapter, which costs some performance. For a fully async path, every middleware and the ORM calls must be async too.

## 103: How does the ORM avoid running a query twice?

A QuerySet caches its results after the first evaluation in `_result_cache`. Iterating again, or calling `len()` after a `for` loop, uses the cache. Calling `.all()`, `.filter()` or `.order_by()` creates a new QuerySet, which has its own empty cache and makes a new query.

## 104: What is the difference between QuerySet.iterator() and iterating a QuerySet?

Normally the QuerySet loads all matching rows into memory, then the cache holds them. `iterator()` streams rows from the database cursor in chunks and does not fill the result cache. Use it for very large result sets, and pass `chunk_size` if the default is wrong for your data.

## 105: How does Django handle database connections per request?

By default, each request opens a connection on first use and closes it at the end of the request, because `CONN_MAX_AGE` is `0`. Set `CONN_MAX_AGE` to a number of seconds to reuse connections between requests, or use `None` for unlimited reuse. Connection pooling is usually better handled by a pooler such as PgBouncer, because it works across processes.

## 106: What does select_for_update do, and when would you use it?

`select_for_update()` locks the selected rows until the end of the transaction, so other transactions must wait before they change them. It must run inside `transaction.atomic()`. Use it for work such as reserving stock, where two requests must not read the same value and both act on it.

```python
with transaction.atomic():
    item = Stock.objects.select_for_update().get(pk=item_id)
    item.quantity -= 1
    item.save()
```

## 107: What is the isolation level behavior with Django transactions?

Django does not set the isolation level for you. It uses the database default, such as READ COMMITTED on PostgreSQL and REPEATABLE READ on MySQL with InnoDB. You can change it with the `OPTIONS` setting for the backend. Plan your locking and retries with that default in mind.

## 108: How do you protect against race conditions in a unique field?

Add a `UniqueConstraint` or `unique=True` so the database enforces the rule, then catch `IntegrityError` in the code that saves. Checking with `exists()` before the save is not safe alone, because two requests can both pass the check before either saves.

## 109: How does Django's ORM build SQL from a QuerySet?

Each lookup adds a node to a query tree in `django.db.models.sql`. The compiler turns that tree into SQL for the active backend, so differences between databases are handled in the backend classes. Calling `str(queryset.query)` shows the SQL, but the exact output depends on the database used.

## 110: What is a database router?

A database router decides which database to use for reads and writes on each model. You list routers in the `DATABASE_ROUTERS` setting, and each router implements `db_for_read`, `db_for_write`, `allow_relation` and `allow_migrate`. Routers are the usual way to send reads to a replica.

## 111: How do you use a read replica?

Define the replica in `DATABASES`, then write a router whose `db_for_read` returns the replica name. Be careful with replication lag: a user who just wrote data may not see it on the replica, so send their next read to the primary for a short period, or use `using("default")` for that query.

## 112: How do you run a raw SQL query safely?

Use `Model.objects.raw()` for a query that returns model instances, or `connection.cursor()` for anything else. Always pass parameters as a second argument so the driver escapes them. Never build the SQL with string formatting from user input, because that opens the door to SQL injection.

```python
from django.db import connection

with connection.cursor() as cursor:
    cursor.execute("SELECT id FROM blog_post WHERE author_id = %s", [author_id])
    rows = cursor.fetchall()
```

## 113: How does Django protect against SQL injection in the ORM?

The ORM passes values as query parameters, not as text in the SQL string. Field names come from the model, so they are not user controlled unless your code passes them in. The main risks are raw SQL, `extra()`, and building `order_by()` or `values()` calls from user input without a whitelist.

## 114: How does the CSRF protection work internally?

Django sets a random secret in a cookie and sends a masked token in each form, which changes on every request to protect against BREACH-style attacks. On an unsafe method, `CsrfViewMiddleware` checks that the token matches the secret. Requests from another origin are checked against `CSRF_TRUSTED_ORIGINS` as well, which matters for HTTPS sites behind a proxy.

## 115: What are the main security settings for production?

Set `DEBUG = False`, keep `SECRET_KEY` out of source control and load it from the environment, and set `ALLOWED_HOSTS` to your domains. Turn on `SECURE_SSL_REDIRECT`, `SESSION_COOKIE_SECURE` and `CSRF_COOKIE_SECURE`, and set `SECURE_HSTS_SECONDS` once HTTPS works everywhere. Run `python manage.py check --deploy` to see what is still missing.

## 116: What is Django's Content Security Policy support?

Django 6.0 added built-in Content Security Policy support. You set the policy with settings and the middleware adds a `Content-Security-Policy` header. Templates can use a nonce for inline scripts, through the `csp_nonce_attr` tag added in Django 6.1, so you avoid `unsafe-inline`. Check the CSP documentation for the exact setting names, because they have changed between releases.

## 117: How do you prevent clickjacking?

`XFrameOptionsMiddleware` sends the `X-Frame-Options` header, and `DENY` is the default in recent versions. Use `@xframe_options_exempt` on a view that needs to be framed, or `@xframe_options_sameorigin` for pages that may be framed by your own site. The CSP `frame-ancestors` directive is the modern alternative.

## 118: How do you design a custom authentication backend?

Write a class with an `authenticate()` method that takes the request and credentials and returns a user or `None`. Add a `get_user()` method so sessions can load the user again. Add the class to `AUTHENTICATION_BACKENDS`. Django tries each backend in order, so a failing backend should return `None` rather than raise.

## 119: How do you implement token-based auth in a Django API?

Session auth works for browsers, but APIs usually need tokens. Django REST Framework provides `TokenAuthentication`, `SessionAuthentication` and JWT packages such as `djangorestframework-simplejwt`. Keep the token signing key secret, set short expiry times, and check permissions in the view, not in the client.

## 120: How does the admin site decide what a user can see?

The admin checks the user's `is_staff` flag, then the permissions on each model. `ModelAdmin` methods such as `has_view_permission()`, `has_change_permission()` and `get_queryset()` can narrow the result per user. Override `get_queryset()` to show each user only their own rows.

## 121: How does the session backend work and how do you scale it?

The default session engine stores data in the database through `django.contrib.sessions`. For speed you can use the cache backend, a cached database backend, or signed cookies, but signed cookies send the data to the browser, so keep the data small. Session data should be cleared with `clearsessions` on a schedule, or the table grows without limit.

## 122: What is the difference between a process model and a worker model in production?

Gunicorn starts a set of worker processes or threads, and each one handles one request at a time in the sync model. Uvicorn with async workers can handle many concurrent connections per process. The right number of workers depends on CPU, memory and whether your code waits on I/O. Benchmark with real traffic before choosing.

## 123: How do you handle long-running work?

Move it out of the request. The request queues a task with the Tasks framework or a worker such as Celery, then returns a response quickly. The client can poll a status endpoint or receive the result through a WebSocket or server-sent events. Make the tasks idempotent, because retries will happen.

## 124: How do you scale a Django app horizontally?

Keep the web processes stateless, which means sessions and uploads go to shared services, not local disk. Put a load balancer in front, use a managed database with replicas, a shared cache such as Redis, and object storage for media. Run migrations as a separate step during deploy, not on each web process.

## 125: How do you find the cause of slow Django views?

Start by counting queries. The Django Debug Toolbar shows queries, timings and templates for a request in development. In production, use an APM tool or log slow queries at the database. Then fix the causes you find, such as N+1 queries, missing indexes, big templates and unbounded result sets.

## 126: What is the difference between a transaction and a savepoint?

A transaction groups changes so they commit or roll back together. A savepoint is a marker inside a transaction that you can roll back to, without losing the work before it. Nested `transaction.atomic()` blocks create savepoints, so a failed inner block can roll back alone if you catch the exception outside it.

## 127: How do you test code that uses on_commit?

In a `TestCase`, `on_commit` callbacks do not run, because the test transaction never commits. Use `self.captureOnCommitCallbacks(execute=True)` to run them inside the test, or use `TransactionTestCase` if the test needs real commits.

```python
from django.test import TestCase

class SignupTests(TestCase):
    def test_welcome_is_queued(self):
        with self.captureOnCommitCallbacks(execute=True):
            create_user("ada@example.com")
```

## 128: How do you mock an external API call in a test?

Patch the name where it is used, not where it is defined. Use `unittest.mock.patch` as a decorator or context manager. Assert the call and the arguments, and test the failure path too.

```python
from unittest.mock import patch
from django.test import TestCase

class PaymentTests(TestCase):
    @patch("shop.payments.client.charge")
    def test_charge_is_called(self, charge):
        charge.return_value = {"status": "ok"}
        ...
        charge.assert_called_once()
```

## 129: How do you write a custom management command?

Create a module in `app/management/commands/`, subclass `BaseCommand`, and implement `handle()`. Add arguments in `add_arguments()`. Django finds the command by its file name, so `purge_drafts.py` runs as `python manage.py purge_drafts`.

```python
from django.core.management.base import BaseCommand

class Command(BaseCommand):
    help = "Delete drafts older than 30 days"

    def handle(self, *args, **options):
        ...
        self.stdout.write(self.style.SUCCESS("Done"))
```

## 130: How does the URL resolver work?

Django walks the `urlpatterns` list in order and stops at the first match. Each `path()` pattern is compiled into a regex-like matcher, and `include()` nests another list under a prefix. Because matching is ordered, a broad pattern placed first can hide a more specific one.

## 131: How do you version a Django API?

Common options are a URL prefix such as `/api/v1/`, a header-based version, or a separate app per version. Keep the models shared and put version-specific serializers and views in each version's package. Remove old versions only after the clients have moved.

## 132: What is the difference between a model's clean() and a form's clean()?

`Model.clean()` checks rules that depend on the model's own fields, and it runs when a `ModelForm` validates or when you call `full_clean()`. `Form.clean()` checks rules across the form's fields and is part of the form flow. Enforce the rules that must hold for every write in the model, and use the form for input messages.

## 133: What is the proper way to store money?

Use `DecimalField` with `max_digits` and `decimal_places`, and never `FloatField`, because binary floats cannot represent most decimal values exactly. Store the currency code next to the amount. Do the arithmetic with `Decimal` objects.

```python
from decimal import Decimal
from django.db import models

class Price(models.Model):
    amount = models.DecimalField(max_digits=12, decimal_places=2)
    currency = models.CharField(max_length=3)

Price(amount=Decimal("19.99"), currency="EUR").save()
```

## 134: How do you add full text search?

For PostgreSQL, use `django.contrib.postgres.search`, which provides `SearchVector`, `SearchQuery` and `SearchRank`. Add a `SearchVectorField` and a GIN index for speed. For larger or fuzzy search, use a dedicated engine such as OpenSearch or Meilisearch and keep it in sync with signals or tasks.

## 135: What are generated fields?

A `GeneratedField` is a database column whose value comes from an expression on other columns. The database keeps it up to date. The `db_persist` option picks between a stored and a virtual column when the database supports both, and Django 6.1 extended support for it.

## 136: What is the difference between Django's JSONField and a separate table?

`JSONField` stores flexible data in one column and lets you query keys with lookups such as `data__color="red"`. A separate table is better when you need foreign keys, strict types, and indexes on many fields. Use `JSONField` for data that you read as a whole, and remember that JSON `null` and SQL NULL are different values.

## 137: How do you implement soft delete?

Add an `is_deleted` or `deleted_at` field, and override the default manager so it excludes deleted rows. Keep a second manager, such as `all_objects`, for admin and restore tasks. Be careful with `on_delete` and unique constraints, because a soft-deleted row still exists in the table.

## 138: What is the difference between select_related and a manual join in production?

`select_related` builds a JOIN from the ORM, so the result is one query with all the columns. A manual join with `raw()` or a custom SQL view can be faster for complex reports, but you lose the model layer and must keep the SQL in step with the schema. Profile both, and prefer the ORM unless the profile shows a clear win.

## 139: How do database functions and expressions fit together?

Expressions such as `Case`, `When`, `Coalesce`, `Subquery` and `OuterRef` let you compute values in the database. `Subquery` runs a correlated query per row, which can be slow on big tables, so check the query plan. Keep the logic in the database when it reduces the amount of data sent to Python.

```python
from django.db.models import OuterRef, Subquery

latest = Comment.objects.filter(post=OuterRef("pk")).order_by("-created_at").values("body")[:1]
posts = Post.objects.annotate(latest_comment=Subquery(latest))
```

## 140: How do you run Django with Docker in production?

Build an image from a slim Python base, install the dependencies from a lock file, and run as a non-root user. The container runs Gunicorn or Uvicorn, reads its settings from environment variables, and serves static files through a CDN or a reverse proxy. Run `collectstatic` at build time and `migrate` as a separate deploy step.

## 141: How do you rotate the SECRET_KEY without logging out everyone?

Django 4.1 added `SECRET_KEY_FALLBACKS`, a list of old keys. Django signs new data with `SECRET_KEY` and accepts data signed with any key in the fallback list. Move the old key to the fallbacks, set the new one as `SECRET_KEY`, and remove the old key after the cookies and tokens have expired.

## 142: How does Django handle time zones?

With `USE_TZ = True`, which is the default in new projects, Django stores datetimes in UTC and returns aware objects. Use `django.utils.timezone.now()` instead of `datetime.now()`, and convert to the user's zone only when displaying. Naive datetimes raise a warning, and mixing them with aware ones raises an error.

## 143: What are the trade-offs of using Django's async ORM with threads?

Some ORM work still runs in a thread through `sync_to_async`, because the database drivers are mostly sync. This is fine for a few calls but can exhaust the thread pool under load. Keep async views for I/O-bound work such as calling other APIs, and do not expect a big gain from async for database-heavy pages.

## 144: How do you design a multi-tenant Django app?

Choose between separate databases per tenant, separate schemas, or a shared schema with a `tenant` foreign key. The shared schema is simplest but needs strict filtering on every query, which a custom manager can enforce. Keep the tenant in the request, set it in middleware, and test that one tenant can never read another tenant's rows.

## 145: How do you handle a slow migration on a large table?

Avoid long locks by splitting the change into steps: add a nullable column, backfill in batches, then add the constraint. On PostgreSQL, create indexes with `CONCURRENTLY` through a `RunSQL` operation, or use `AddIndexConcurrently` from `django.contrib.postgres.operations`, which must run outside a transaction. Test the migration on a copy of production data first.

## 146: What is the difference between a model's default and a database default?

`default=` is a Python value that Django sets when it builds the instance. `db_default=` is a value the database uses when the column is omitted, which Django added in version 5.0. Use `db_default` when other tools or raw SQL insert rows, and combine it with `Now()` for timestamps.

## 147: How do you handle a Django upgrade across major versions?

Upgrade one major version at a time, such as 5.2 to 6.0 and then to 6.1, because each release removes deprecated APIs. Run the test suite with deprecation warnings shown, for example `python -Wd manage.py test`, fix the deprecation notices, and read the release notes for the removed items. Update third-party packages first, and keep the Python version in the supported range.

## 148: How do you design a secure file download endpoint?

Do not serve files from a public folder that anyone can guess. Store them in private storage, check the user's permission in the view, and return the file with `FileResponse`, which streams the content. Set `Content-Disposition` for the file name, and use signed URLs with an expiry time if you must serve the file from a CDN.

```python
from django.http import FileResponse, Http404

def download(request, pk):
    doc = get_object_or_404(Document, pk=pk, owner=request.user)
    return FileResponse(doc.file.open("rb"), as_attachment=True, filename=doc.name)
```

## 149: How would you debug a production issue where requests intermittently return 500 errors?

Start with the logs and the error reporting tool, which Django sends through the `django.request` logger. Check whether the errors share a view, a deploy, a database error or a timeout. Reproduce with the same data, and add a test. Tune the `LOGGING` setting to keep the stack traces, and use `ADMINS` or an error service to get alerts with the full context.

## 150: How do you decide between a Django view, a background task and a separate service?

Keep work in the request when it is short, needed for the response, and uses the same data. Move it to a background task when the user does not need to wait and the job can be retried. Split a separate service when the work has a different scaling profile, a different team or a different technology. Start in one codebase, because a modular monolith is easier to run and change than many small services.
