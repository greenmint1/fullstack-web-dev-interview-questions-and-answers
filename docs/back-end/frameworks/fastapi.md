# FastAPI Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 FastAPI questions: 50 easy, 50 moderate and 50 advanced. The answers target FastAPI 0.166.0 on a current Python 3 release, with Pydantic v2, the lifespan context manager and `Annotated` dependencies. Older patterns such as `@app.on_event` and Pydantic v1 APIs are mentioned only where you still meet them in existing projects.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is FastAPI?](#1-what-is-fastapi)
- [2: How do you install FastAPI and start a development server?](#2-how-do-you-install-fastapi-and-start-a-development-server)
- [3: What does a minimal FastAPI app look like?](#3-what-does-a-minimal-fastapi-app-look-like)
- [4: How do you define a path operation?](#4-how-do-you-define-a-path-operation)
- [5: What is a path parameter and how do you declare one?](#5-what-is-a-path-parameter-and-how-do-you-declare-one)
- [6: How does FastAPI handle the type of a path parameter?](#6-how-does-fastapi-handle-the-type-of-a-path-parameter)
- [7: What is a query parameter?](#7-what-is-a-query-parameter)
- [8: How do you make a query parameter optional?](#8-how-do-you-make-a-query-parameter-optional)
- [9: How do you declare a request body?](#9-how-do-you-declare-a-request-body)
- [10: What is Pydantic, and why does FastAPI use it?](#10-what-is-pydantic-and-why-does-fastapi-use-it)
- [11: How do you add validation rules to a field?](#11-how-do-you-add-validation-rules-to-a-field)
- [12: What does FastAPI return when validation fails?](#12-what-does-fastapi-return-when-validation-fails)
- [13: Where are the automatic API docs?](#13-where-are-the-automatic-api-docs)
- [14: How do you set a custom status code for a response?](#14-how-do-you-set-a-custom-status-code-for-a-response)
- [15: What does response_model do?](#15-what-does-response_model-do)
- [16: What is the difference between def and async def path operations?](#16-what-is-the-difference-between-def-and-async-def-path-operations)
- [17: How do you read a header?](#17-how-do-you-read-a-header)
- [18: How do you read a cookie?](#18-how-do-you-read-a-cookie)
- [19: What are Query, Path, Header, Cookie, and Body?](#19-what-are-query-path-header-cookie-and-body)
- [20: How do you accept form data?](#20-how-do-you-accept-form-data)
- [21: How do you accept an uploaded file?](#21-how-do-you-accept-an-uploaded-file)
- [22: What is an APIRouter?](#22-what-is-an-apirouter)
- [23: How do you add a prefix to a whole group of routes?](#23-how-do-you-add-a-prefix-to-a-whole-group-of-routes)
- [24: What is a dependency in FastAPI?](#24-what-is-a-dependency-in-fastapi)
- [25: How do you declare a dependency with Annotated?](#25-how-do-you-declare-a-dependency-with-annotated)
- [26: How does FastAPI turn a return value into a response?](#26-how-does-fastapi-turn-a-return-value-into-a-response)
- [27: What is Starlette, and how does it relate to FastAPI?](#27-what-is-starlette-and-how-does-it-relate-to-fastapi)
- [28: What is ASGI?](#28-what-is-asgi)
- [29: What is Uvicorn?](#29-what-is-uvicorn)
- [30: How do you return a 404 error when a record is missing?](#30-how-do-you-return-a-404-error-when-a-record-is-missing)
- [31: How do you set the title, version and description of the API?](#31-how-do-you-set-the-title-version-and-description-of-the-api)
- [32: What is the difference between PUT and PATCH in FastAPI?](#32-what-is-the-difference-between-put-and-patch-in-fastapi)
- [33: How do you give a request body field a default value?](#33-how-do-you-give-a-request-body-field-a-default-value)
- [34: How do you add tags to endpoints in the docs?](#34-how-do-you-add-tags-to-endpoints-in-the-docs)
- [35: How does FastAPI use a function's docstring?](#35-how-does-fastapi-use-a-functions-docstring)
- [36: How do you get the raw Request object in a path operation?](#36-how-do-you-get-the-raw-request-object-in-a-path-operation)
- [37: How do you run work after sending the response?](#37-how-do-you-run-work-after-sending-the-response)
- [38: How do you enable CORS?](#38-how-do-you-enable-cors)
- [39: What is middleware?](#39-what-is-middleware)
- [40: How do you read settings from environment variables?](#40-how-do-you-read-settings-from-environment-variables)
- [41: How do you accept a list of values in a query string?](#41-how-do-you-accept-a-list-of-values-in-a-query-string)
- [42: How do you limit a query parameter to a fixed set of values?](#42-how-do-you-limit-a-query-parameter-to-a-fixed-set-of-values)
- [43: How do you test a FastAPI app without starting a server?](#43-how-do-you-test-a-fastapi-app-without-starting-a-server)
- [44: What is the default port for the development server?](#44-what-is-the-default-port-for-the-development-server)
- [45: How do you run several worker processes?](#45-how-do-you-run-several-worker-processes)
- [46: What is the default status code for a path operation?](#46-what-is-the-default-status-code-for-a-path-operation)
- [47: How do you return an empty 204 response?](#47-how-do-you-return-an-empty-204-response)
- [48: How do you mark an endpoint as deprecated?](#48-how-do-you-mark-an-endpoint-as-deprecated)
- [49: How do you hide an endpoint from the OpenAPI docs?](#49-how-do-you-hide-an-endpoint-from-the-openapi-docs)
- [50: What does a request with a wrong JSON type produce?](#50-what-does-a-request-with-a-wrong-json-type-produce)

### Moderate Questions (51-100)

- [51: How does the lifespan context manager work?](#51-how-does-the-lifespan-context-manager-work)
- [52: How do you share a resource such as a database pool across requests?](#52-how-do-you-share-a-resource-such-as-a-database-pool-across-requests)
- [53: How does a dependency with yield work?](#53-how-does-a-dependency-with-yield-work)
- [54: How do you build a dependency that returns the current user?](#54-how-do-you-build-a-dependency-that-returns-the-current-user)
- [55: How do sub-dependencies work?](#55-how-do-sub-dependencies-work)
- [56: How do you turn off dependency caching for one dependency?](#56-how-do-you-turn-off-dependency-caching-for-one-dependency)
- [57: How do you apply a dependency to every route in a router?](#57-how-do-you-apply-a-dependency-to-every-route-in-a-router)
- [58: What is the create and read model pattern?](#58-what-is-the-create-and-read-model-pattern)
- [59: What are response_model_exclude_unset and response_model_exclude_none?](#59-what-are-response_model_exclude_unset-and-response_model_exclude_none)
- [60: What changed between Pydantic v1 and v2 in FastAPI code?](#60-what-changed-between-pydantic-v1-and-v2-in-fastapi-code)
- [61: How do you return ORM objects from a route?](#61-how-do-you-return-orm-objects-from-a-route)
- [62: How do you write a custom field validator in Pydantic v2?](#62-how-do-you-write-a-custom-field-validator-in-pydantic-v2)
- [63: What is a model validator and when do you use it?](#63-what-is-a-model-validator-and-when-do-you-use-it)
- [64: How do you use an alias for a field?](#64-how-do-you-use-an-alias-for-a-field)
- [65: How do you handle a long task without making the client wait?](#65-how-do-you-handle-a-long-task-without-making-the-client-wait)
- [66: What is StreamingResponse used for?](#66-what-is-streamingresponse-used-for)
- [67: How do you handle one custom exception across the whole app?](#67-how-do-you-handle-one-custom-exception-across-the-whole-app)
- [68: How do you change the default 422 error format?](#68-how-do-you-change-the-default-422-error-format)
- [69: When do you return a JSONResponse instead of raising HTTPException?](#69-when-do-you-return-a-jsonresponse-instead-of-raising-httpexception)
- [70: How do you set a response header from inside a route?](#70-how-do-you-set-a-response-header-from-inside-a-route)
- [71: How do you write a WebSocket endpoint?](#71-how-do-you-write-a-websocket-endpoint)
- [72: How do you accept several uploaded files?](#72-how-do-you-accept-several-uploaded-files)
- [73: How do you override a dependency in tests?](#73-how-do-you-override-a-dependency-in-tests)
- [74: How do you test async endpoints?](#74-how-do-you-test-async-endpoints)
- [75: Why should you avoid blocking calls inside async def routes?](#75-why-should-you-avoid-blocking-calls-inside-async-def-routes)
- [76: How do you use SQLAlchemy with FastAPI?](#76-how-do-you-use-sqlalchemy-with-fastapi)
- [77: What is a connection pool, and why does it matter for a FastAPI app?](#77-what-is-a-connection-pool-and-why-does-it-matter-for-a-fastapi-app)
- [78: How do you use Alembic with FastAPI?](#78-how-do-you-use-alembic-with-fastapi)
- [79: How do you use Jinja2 templates in FastAPI?](#79-how-do-you-use-jinja2-templates-in-fastapi)
- [80: How do you serve static files?](#80-how-do-you-serve-static-files)
- [81: How do you add gzip compression?](#81-how-do-you-add-gzip-compression)
- [82: How do you redirect HTTP traffic to HTTPS or limit accepted hosts?](#82-how-do-you-redirect-http-traffic-to-https-or-limit-accepted-hosts)
- [83: How do you rate limit an endpoint?](#83-how-do-you-rate-limit-an-endpoint)
- [84: How do you hide a field from the response but keep it for internal use?](#84-how-do-you-hide-a-field-from-the-response-but-keep-it-for-internal-use)
- [85: How do you accept a JSON body that is a plain list?](#85-how-do-you-accept-a-json-body-that-is-a-plain-list)
- [86: What does Body(embed=True) do?](#86-what-does-bodyembedtrue-do)
- [87: How do you combine several body parameters?](#87-how-do-you-combine-several-body-parameters)
- [88: How do you use a discriminated union in a request body?](#88-how-do-you-use-a-discriminated-union-in-a-request-body)
- [89: How do you document possible error responses?](#89-how-do-you-document-possible-error-responses)
- [90: How do you organize a larger FastAPI project?](#90-how-do-you-organize-a-larger-fastapi-project)
- [91: What is an application factory?](#91-what-is-an-application-factory)
- [92: How do you change the URL where the docs appear?](#92-how-do-you-change-the-url-where-the-docs-appear)
- [93: How do you add descriptions for tags in the docs?](#93-how-do-you-add-descriptions-for-tags-in-the-docs)
- [94: How do you use the Literal type for a path parameter?](#94-how-do-you-use-the-literal-type-for-a-path-parameter)
- [95: What is the difference between a required parameter and an optional one?](#95-what-is-the-difference-between-a-required-parameter-and-an-optional-one)
- [96: How do you pass the same settings object to many dependencies?](#96-how-do-you-pass-the-same-settings-object-to-many-dependencies)
- [97: How do you read the client IP address behind a proxy?](#97-how-do-you-read-the-client-ip-address-behind-a-proxy)
- [98: How do you return a plain text or HTML response?](#98-how-do-you-return-a-plain-text-or-html-response)
- [99: How do you log requests and responses?](#99-how-do-you-log-requests-and-responses)
- [100: How do you write a unit test for a dependency on its own?](#100-how-do-you-write-a-unit-test-for-a-dependency-on-its-own)

### Advanced Questions (101-150)

- [101: Walk through what happens to a request from arrival to response.](#101-walk-through-what-happens-to-a-request-from-arrival-to-response)
- [102: How does FastAPI decide where each parameter comes from?](#102-how-does-fastapi-decide-where-each-parameter-comes-from)
- [103: How is the dependency graph built and cached?](#103-how-is-the-dependency-graph-built-and-cached)
- [104: How does FastAPI run a plain def function?](#104-how-does-fastapi-run-a-plain-def-function)
- [105: How do you change the thread pool size for sync code?](#105-how-do-you-change-the-thread-pool-size-for-sync-code)
- [106: Why is a blocking call in an async route so harmful?](#106-why-is-a-blocking-call-in-an-async-route-so-harmful)
- [107: How does a yield dependency interact with the response?](#107-how-does-a-yield-dependency-interact-with-the-response)
- [108: How does the ASGI lifespan protocol work?](#108-how-does-the-asgi-lifespan-protocol-work)
- [109: Why do many production setups use Gunicorn with Uvicorn workers?](#109-why-do-many-production-setups-use-gunicorn-with-uvicorn-workers)
- [110: What belongs in a production deployment of a FastAPI app?](#110-what-belongs-in-a-production-deployment-of-a-fastapi-app)
- [111: What is root_path, and when do you need it?](#111-what-is-root_path-and-when-do-you-need-it)
- [112: How do OAuth2 scopes work with Security?](#112-how-do-oauth2-scopes-work-with-security)
- [113: Why should you avoid storing JWTs in localStorage?](#113-why-should-you-avoid-storing-jwts-in-localstorage)
- [114: How do you protect a cookie-authenticated API against CSRF?](#114-how-do-you-protect-a-cookie-authenticated-api-against-csrf)
- [115: How do you avoid SQL injection in FastAPI?](#115-how-do-you-avoid-sql-injection-in-fastapi)
- [116: How do you limit request body size?](#116-how-do-you-limit-request-body-size)
- [117: How would you design pagination for a large collection?](#117-how-would-you-design-pagination-for-a-large-collection)
- [118: How do you make a POST endpoint safe to retry?](#118-how-do-you-make-a-post-endpoint-safe-to-retry)
- [119: How do you stream data from a slow source without blocking the event loop?](#119-how-do-you-stream-data-from-a-slow-source-without-blocking-the-event-loop)
- [120: Pydantic validation costs CPU. How do you reduce it on hot paths?](#120-pydantic-validation-costs-cpu-how-do-you-reduce-it-on-hot-paths)
- [121: How do you speed up JSON responses?](#121-how-do-you-speed-up-json-responses)
- [122: How do you cache responses?](#122-how-do-you-cache-responses)
- [123: How do you version an API?](#123-how-do-you-version-an-api)
- [124: How do you generate a client from the OpenAPI schema?](#124-how-do-you-generate-a-client-from-the-openapi-schema)
- [125: How do you customize the OpenAPI schema?](#125-how-do-you-customize-the-openapi-schema)
- [126: How do you keep in-memory state consistent across several workers?](#126-how-do-you-keep-in-memory-state-consistent-across-several-workers)
- [127: How does graceful shutdown work?](#127-how-does-graceful-shutdown-work)
- [128: How do you add request IDs and tracing?](#128-how-do-you-add-request-ids-and-tracing)
- [129: How do you use OpenTelemetry with FastAPI?](#129-how-do-you-use-opentelemetry-with-fastapi)
- [130: How do you set timeouts on calls to other services?](#130-how-do-you-set-timeouts-on-calls-to-other-services)
- [131: How do you add retries to outbound calls?](#131-how-do-you-add-retries-to-outbound-calls)
- [132: What is the risk of creating a new httpx client or database engine per request?](#132-what-is-the-risk-of-creating-a-new-httpx-client-or-database-engine-per-request)
- [133: How do you handle work that must finish even if the client disconnects?](#133-how-do-you-handle-work-that-must-finish-even-if-the-client-disconnects)
- [134: How do you avoid N+1 queries in a FastAPI app?](#134-how-do-you-avoid-n1-queries-in-a-fastapi-app)
- [135: How would you benchmark a FastAPI service?](#135-how-would-you-benchmark-a-fastapi-service)
- [136: Why might a FastAPI endpoint be slower than expected?](#136-why-might-a-fastapi-endpoint-be-slower-than-expected)
- [137: How does dependency injection help with testing compared with global singletons?](#137-how-does-dependency-injection-help-with-testing-compared-with-global-singletons)
- [138: What is the risk of using a database session inside a background task?](#138-what-is-the-risk-of-using-a-database-session-inside-a-background-task)
- [139: A service returns 500 errors under load with "too many connections". What do you check?](#139-a-service-returns-500-errors-under-load-with-too-many-connections-what-do-you-check)
- [140: A team wants to move a Flask app to FastAPI. How do you approach it?](#140-a-team-wants-to-move-a-flask-app-to-fastapi-how-do-you-approach-it)
- [141: How would you call an external API with retries, timeouts and a shared client?](#141-how-would-you-call-an-external-api-with-retries-timeouts-and-a-shared-client)
- [142: How do you accept a very large file upload without running out of memory?](#142-how-do-you-accept-a-very-large-file-upload-without-running-out-of-memory)
- [143: How do you mix sync and async code safely in one app?](#143-how-do-you-mix-sync-and-async-code-safely-in-one-app)
- [144: How would you design a multi-tenant API?](#144-how-would-you-design-a-multi-tenant-api)
- [145: A team reuses one Pydantic model for database rows and API responses. What is the risk?](#145-a-team-reuses-one-pydantic-model-for-database-rows-and-api-responses-what-is-the-risk)
- [146: How do you prevent mass assignment on update endpoints?](#146-how-do-you-prevent-mass-assignment-on-update-endpoints)
- [147: What do you check when validating a JWT in FastAPI?](#147-what-do-you-check-when-validating-a-jwt-in-fastapi)
- [148: Should you put authentication in middleware or in a dependency?](#148-should-you-put-authentication-in-middleware-or-in-a-dependency)
- [149: A client gets 422 errors after a release, but the body looks correct. What do you check?](#149-a-client-gets-422-errors-after-a-release-but-the-body-looks-correct-what-do-you-check)
- [150: When would you choose FastAPI over Django for a new project?](#150-when-would-you-choose-fastapi-over-django-for-a-new-project)

---

# Easy Questions (1-50)

## 1: What is FastAPI?

FastAPI is a Python web framework for building APIs. It is built on Starlette for the web layer and Pydantic for data validation. You write normal Python type hints on your function parameters, and FastAPI uses them to validate input, convert types, and generate OpenAPI docs.

## 2: How do you install FastAPI and start a development server?

Install the standard extras with `pip install "fastapi[standard]"`. That pulls in Uvicorn and the `fastapi` command. Then run `fastapi dev main.py` to start a development server with auto reload. The server listens on port 8000 by default.

## 3: What does a minimal FastAPI app look like?

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def read_root():
    return {"message": "Hello, world"}
```

The `app` object is an ASGI application. Any server that speaks ASGI, such as Uvicorn, can run it.

## 4: How do you define a path operation?

A path operation is a function tied to an HTTP method and a URL path. You register it with a decorator on the app or a router, such as `@app.get`, `@app.post`, `@app.put`, `@app.patch` or `@app.delete`. The function's return value becomes the response body.

## 5: What is a path parameter and how do you declare one?

A path parameter is a part of the URL that changes per request. You put its name in curly braces in the path and add a function argument with the same name.

```python
@app.get("/items/{item_id}")
def read_item(item_id: int):
    return {"item_id": item_id}
```

## 6: How does FastAPI handle the type of a path parameter?

FastAPI converts the raw string from the URL into the type you declared. If you declare `item_id: int`, the string `"42"` becomes the integer `42`. If the value cannot be converted, such as `"abc"`, FastAPI returns a 422 error that explains which field failed.

## 7: What is a query parameter?

A query parameter is a function argument that is not part of the path. FastAPI reads it from the query string, so `/items?skip=10` sets `skip` to 10. Any function argument that is a simple type and is not in the path is treated as a query parameter.

## 8: How do you make a query parameter optional?

Give it a default value. A `None` default with a union type makes it optional. Python 3.10 and newer support the `str | None` syntax.

```python
@app.get("/search")
def search(q: str | None = None, limit: int = 10):
    return {"q": q, "limit": limit}
```

## 9: How do you declare a request body?

Define a Pydantic model that inherits from `BaseModel`, then add a function parameter typed with that model. FastAPI reads the JSON body, validates it against the model, and passes you an instance.

```python
from pydantic import BaseModel


class Item(BaseModel):
    name: str
    price: float
    in_stock: bool = True


@app.post("/items")
def create_item(item: Item):
    return item
```

## 10: What is Pydantic, and why does FastAPI use it?

Pydantic is a data validation library that uses Python type hints to define models. FastAPI uses it for request bodies, response models, query and path parameter types, and settings. Pydantic validates the data, converts types where it can, and gives clear error messages. FastAPI also uses the same models to build the OpenAPI schema.

## 11: How do you add validation rules to a field?

Use `Field` from Pydantic and pass constraints such as `min_length`, `max_length`, `ge`, `le` or `pattern`. You can also use `Annotated` with `Field`.

```python
from typing import Annotated
from pydantic import BaseModel, Field


class User(BaseModel):
    username: Annotated[str, Field(min_length=3, max_length=20)]
    age: int = Field(ge=0, le=150)
```

## 12: What does FastAPI return when validation fails?

FastAPI returns a 422 response with a JSON body that has a `detail` list. Each entry gives the location of the bad value, such as `["body", "price"]`, a message, and the error type. You do not need to write this check yourself.

## 13: Where are the automatic API docs?

FastAPI serves Swagger UI at `/docs` and ReDoc at `/redoc`. The raw OpenAPI schema is at `/openapi.json`. These pages are generated from your type hints and models, so they stay in sync with the code.

## 14: How do you set a custom status code for a response?

Pass `status_code` to the decorator. You can use a plain integer or a constant from `fastapi.status`.

```python
from fastapi import FastAPI, status

@app.post("/items", status_code=status.HTTP_201_CREATED)
def create_item(item: Item):
    return item
```

## 15: What does response_model do?

`response_model` tells FastAPI what shape the response should have. FastAPI filters the returned data to match that model, validates it, and documents it in OpenAPI. This is the main way to hide fields such as password hashes from responses.

```python
@app.get("/users/me", response_model=PublicUser)
def read_me():
    return get_current_user_record()
```

## 16: What is the difference between def and async def path operations?

An `async def` function runs directly on the event loop, so it should only call non-blocking code, such as `await` on an async database driver. A plain `def` function runs in a worker thread pool, which is the right choice for blocking libraries. Both work, but calling a blocking function inside `async def` stalls every other request on that worker.

## 17: How do you read a header?

Use `Header` from `fastapi` as the default value. FastAPI converts underscores in the argument name to hyphens, so `user_agent: str | None = Header(default=None)` reads the `User-Agent` header.

## 18: How do you read a cookie?

Use `Cookie` from `fastapi` the same way you use `Query` or `Header`.

```python
from fastapi import Cookie

@app.get("/profile")
def profile(session_id: str | None = Cookie(default=None)):
    return {"session_id": session_id}
```

## 19: What are Query, Path, Header, Cookie, and Body?

They are parameter markers that tell FastAPI where a value comes from. `Path` reads from the URL path, `Query` from the query string, `Header` from request headers, `Cookie` from cookies, and `Body` from the request body. They also accept validation options such as `min_length` or `gt`. When you use a plain Python type with no marker, FastAPI decides the source for you.

## 20: How do you accept form data?

Use `Form` and install `python-multipart`, because FastAPI needs it to parse form bodies. Form fields are sent as `application/x-www-form-urlencoded` or `multipart/form-data`.

```python
from fastapi import Form

@app.post("/login")
def login(username: str = Form(), password: str = Form()):
    return {"username": username}
```

## 21: How do you accept an uploaded file?

Declare a parameter with type `UploadFile` from `fastapi`. The object is backed by a spooled file, so large uploads do not have to fit in memory. Read it with `await file.read()` or use `file.file` for a file-like object. The form field must be sent as `multipart/form-data`.

## 22: What is an APIRouter?

`APIRouter` is a way to group path operations, usually by feature or resource. You define routes on the router and then add it to the main app with `app.include_router`. It keeps large projects organized, and it is the same idea as a Flask blueprint or an Express router.

```python
from fastapi import APIRouter

router = APIRouter(prefix="/users", tags=["users"])


@router.get("/")
def list_users():
    return []


app.include_router(router)
```

## 23: How do you add a prefix to a whole group of routes?

Set `prefix` on the `APIRouter`, or pass `prefix` to `app.include_router`. The prefix is added in front of every path in that router. You can combine both, and FastAPI joins them.

## 24: What is a dependency in FastAPI?

A dependency is a function that FastAPI calls before your path operation runs, and whose result is passed in as an argument. You use dependencies for shared logic such as reading a token, opening a database session or checking permissions. You declare one with `Depends`.

## 25: How do you declare a dependency with Annotated?

Put `Depends` inside an `Annotated` type alias. This keeps the signature clean and lets you reuse the same type in many routes.

```python
from typing import Annotated
from fastapi import Depends


def get_settings():
    return {"app_name": "demo"}


SettingsDep = Annotated[dict, Depends(get_settings)]


@app.get("/info")
def info(settings: SettingsDep):
    return settings
```

## 26: How does FastAPI turn a return value into a response?

If you return a dict, list, Pydantic model or other supported value, FastAPI converts it to JSON with its JSON encoder and sends it with a 200 status code by default. If you need control over headers, cookies or the media type, return a `Response` object yourself, such as `JSONResponse` or `PlainTextResponse`.

## 27: What is Starlette, and how does it relate to FastAPI?

Starlette is a lightweight ASGI toolkit that handles routing, middleware, requests, responses and WebSockets. FastAPI is built on top of it and adds type-hint based validation, dependency injection and automatic OpenAPI docs. Because of this, FastAPI objects such as `Request`, `Response` and middleware classes often come straight from Starlette.

## 28: What is ASGI?

ASGI stands for Asynchronous Server Gateway Interface. It is the async successor to WSGI, and it defines how a web server talks to a Python web app. ASGI supports async request handling, WebSockets and lifespan events, which WSGI does not. FastAPI apps are ASGI apps.

## 29: What is Uvicorn?

Uvicorn is an ASGI server. It accepts HTTP and WebSocket connections and passes them to your FastAPI app. The `fastapi` CLI uses Uvicorn under the hood, and you can also start it directly with `uvicorn main:app --reload`.

## 30: How do you return a 404 error when a record is missing?

Raise `HTTPException` with a status code and a detail message. FastAPI turns it into a JSON response.

```python
from fastapi import HTTPException

@app.get("/items/{item_id}")
def read_item(item_id: int):
    if item_id not in fake_db:
        raise HTTPException(status_code=404, detail="Item not found")
    return fake_db[item_id]
```

## 31: How do you set the title, version and description of the API?

Pass them to the `FastAPI` constructor. These values appear at the top of the Swagger UI and in the OpenAPI schema.

```python
app = FastAPI(
    title="Shop API",
    version="1.2.0",
    description="Endpoints for products and orders.",
)
```

## 32: What is the difference between PUT and PATCH in FastAPI?

FastAPI does not choose the semantics for you. `PUT` usually replaces the whole resource, so the body is a full model. `PATCH` changes part of it, so you often use a model where every field is optional and call `model_dump(exclude_unset=True)` so that fields the client did not send are left alone.

## 33: How do you give a request body field a default value?

Assign a default in the Pydantic model. FastAPI uses it when the client leaves the field out of the JSON body.

```python
class Item(BaseModel):
    name: str
    description: str | None = None
    tax: float = 0.0
```

## 34: How do you add tags to endpoints in the docs?

Pass `tags` to the decorator or to the router. Swagger UI groups endpoints under each tag.

```python
@app.get("/users", tags=["users"])
def list_users():
    return []
```

## 35: How does FastAPI use a function's docstring?

The first lines of the docstring become the endpoint description in the OpenAPI schema and in Swagger UI. You can also pass `summary` and `description` directly to the decorator if you want different text.

## 36: How do you get the raw Request object in a path operation?

Add a parameter annotated with `Request` from `fastapi`. It gives you access to the URL, headers, client address and the body stream.

```python
from fastapi import Request

@app.get("/whoami")
def whoami(request: Request):
    return {"client": request.client.host}
```

## 37: How do you run work after sending the response?

Add a `BackgroundTasks` parameter and call `background_tasks.add_task(func, *args)`. The task runs after the response has been sent, in the same process. Use it for small jobs such as sending an email. For heavy or retried jobs, use a real task queue.

## 38: How do you enable CORS?

Add Starlette's `CORSMiddleware` with the allowed origins, methods and headers. Browsers enforce CORS, so this matters when a front-end on another origin calls your API.

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://example.com"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## 39: What is middleware?

Middleware is code that wraps every request and response. It runs before your route and after it. FastAPI supports it through `@app.middleware("http")` for simple cases, or through `app.add_middleware` with a class for reusable middleware.

## 40: How do you read settings from environment variables?

Use `pydantic-settings`, which is a separate package. Define a class that inherits from `BaseSettings`, and its fields are filled from environment variables with matching names.

```python
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    database_url: str
    debug: bool = False


settings = Settings()
```

## 41: How do you accept a list of values in a query string?

Declare the parameter as a list and wrap it with `Query`. `/items?tag=a&tag=b` then gives `["a", "b"]`.

```python
from typing import Annotated
from fastapi import Query

@app.get("/items")
def read_items(tag: Annotated[list[str] | None, Query()] = None):
    return {"tags": tag}
```

## 42: How do you limit a query parameter to a fixed set of values?

Use an `Enum` or a `Literal` type. FastAPI rejects any other value with a 422 error and shows the choices in the docs.

```python
from typing import Literal

@app.get("/items")
def read_items(sort: Literal["asc", "desc"] = "asc"):
    return {"sort": sort}
```

## 43: How do you test a FastAPI app without starting a server?

Use `TestClient` from `fastapi.testclient`. It sends requests straight to the ASGI app and needs `httpx` installed. You call `client.get`, `client.post` and so on, and then check `response.status_code` and `response.json()`.

```python
from fastapi.testclient import TestClient

client = TestClient(app)


def test_root():
    response = client.get("/")
    assert response.status_code == 200
```

## 44: What is the default port for the development server?

The `fastapi dev` command and a plain `uvicorn` run both listen on port 8000 unless you change it with `--port`.

## 45: How do you run several worker processes?

Pass `--workers` to Uvicorn, for example `uvicorn main:app --workers 4`. Each worker is a separate process with its own copy of your app, so the lifespan runs once per worker and in-memory state is not shared between them.

## 46: What is the default status code for a path operation?

It is 200 OK. Use `status_code` on the decorator when the operation should return something else, such as 201 for a created resource or 204 for a response with no body.

## 47: How do you return an empty 204 response?

Set `status_code=204` and return `None`, or return a `Response` with no content. A 204 response must not have a body, so FastAPI sends none.

```python
from fastapi import Response, status

@app.delete("/items/{item_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_item(item_id: int):
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

## 48: How do you mark an endpoint as deprecated?

Pass `deprecated=True` to the decorator. The docs mark the endpoint as deprecated, but FastAPI still serves it.

## 49: How do you hide an endpoint from the OpenAPI docs?

Pass `include_in_schema=False` to the decorator. The route still works, but it does not appear in `/docs` or `/openapi.json`.

## 50: What does a request with a wrong JSON type produce?

FastAPI returns a 422 response listing the field and the expected type. For example, sending `"price": "abc"` for a `float` field gives an error at `["body", "price"]`. The check happens before your function runs.

# Moderate Questions (51-100)

## 51: How does the lifespan context manager work?

You write an async function decorated with `@asynccontextmanager` that runs setup code before a `yield` and cleanup code after it. Pass it to `FastAPI(lifespan=...)`. FastAPI runs the code before the `yield` at startup and the code after it at shutdown. It replaces the older `@app.on_event("startup")` and `@app.on_event("shutdown")` hooks.

## 52: How do you share a resource such as a database pool across requests?

Create it once in the lifespan and store it on `app.state`. Routes and dependencies can then read it from `request.app.state`.

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request
import httpx


@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.http = httpx.AsyncClient(timeout=5)
    yield
    await app.state.http.aclose()


app = FastAPI(lifespan=lifespan)


@app.get("/remote")
async def remote(request: Request):
    response = await request.app.state.http.get("https://example.com")
    return {"status": response.status_code}
```

## 53: How does a dependency with yield work?

A dependency can use `yield` to provide a value and then run cleanup. The code before `yield` runs before the path operation, and the code after `yield` runs when the request is finished. This is the standard way to open a database session per request and close it afterward.

```python
def get_session():
    session = SessionLocal()
    try:
        yield session
    finally:
        session.close()
```

## 54: How do you build a dependency that returns the current user?

Use `OAuth2PasswordBearer` from `fastapi.security` to read the bearer token from the `Authorization` header. Then write a dependency that decodes the token, loads the user and raises `HTTPException` with status 401 if anything is wrong.

```python
from typing import Annotated
from fastapi import Depends, HTTPException
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")


def get_current_user(token: Annotated[str, Depends(oauth2_scheme)]):
    user = decode_token_and_load_user(token)  # your own helper
    if user is None:
        raise HTTPException(status_code=401, detail="Invalid token")
    return user


CurrentUser = Annotated[dict, Depends(get_current_user)]
```

## 55: How do sub-dependencies work?

A dependency can declare its own dependencies, and FastAPI resolves the whole tree for you. If two parts of the tree need the same dependency, FastAPI calls it once per request and reuses the result. This is called dependency caching.

## 56: How do you turn off dependency caching for one dependency?

Pass `use_cache=False` to `Depends`. FastAPI then calls that dependency again every time it appears in the request, which is useful when you need a fresh value each time.

## 57: How do you apply a dependency to every route in a router?

Pass `dependencies=[...]` to the `APIRouter` constructor or to `include_router`. The dependency runs for each route in that group, and its return value is discarded. Use this for checks such as requiring an API key, not for values you need in the function.

```python
router = APIRouter(dependencies=[Depends(verify_api_key)])
```

## 58: What is the create and read model pattern?

You define separate models for input and output. For example, `UserCreate` has `email` and `password`, while `UserPublic` has `id` and `email` only. The route accepts `UserCreate` and sets `response_model=UserPublic`. This keeps password hashes and internal fields out of responses.

## 59: What are response_model_exclude_unset and response_model_exclude_none?

They are options on the decorator that remove fields from the response. `response_model_exclude_unset=True` drops fields the server never set, and `response_model_exclude_none=True` drops fields whose value is `None`. Use them carefully, because removing fields can change the contract clients expect.

## 60: What changed between Pydantic v1 and v2 in FastAPI code?

Several names changed. `.dict()` became `.model_dump()`, `.json()` became `.model_dump_json()`, and `class Config: orm_mode = True` became `model_config = ConfigDict(from_attributes=True)`. `@validator` became `@field_validator`, and `@root_validator` became `@model_validator`. Current FastAPI releases target Pydantic v2 only.

## 61: How do you return ORM objects from a route?

Set `from_attributes=True` in the model config so Pydantic reads attributes instead of dict keys. Then return the ORM object and set `response_model` to the Pydantic model.

```python
from pydantic import BaseModel, ConfigDict


class UserPublic(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    email: str
```

## 62: How do you write a custom field validator in Pydantic v2?

Use `@field_validator` on a classmethod. It receives the value and returns the cleaned value, or raises `ValueError`.

```python
from pydantic import BaseModel, field_validator


class Signup(BaseModel):
    email: str

    @field_validator("email")
    @classmethod
    def lowercase_email(cls, value: str) -> str:
        if "@" not in value:
            raise ValueError("email must contain @")
        return value.lower()
```

## 63: What is a model validator and when do you use it?

`@model_validator(mode="after")` runs after all fields are validated, so you can check rules that involve several fields. For example, you can confirm that `password` and `password_confirm` match. Use `mode="before"` when you need to change the raw input first.

## 64: How do you use an alias for a field?

Use `Field(alias=...)`. The alias is the name the client sends and receives in JSON, while the Python attribute keeps its normal name. This lets you use snake_case in Python and camelCase in the API.

```python
class Profile(BaseModel):
    display_name: str = Field(alias="displayName")
```

## 65: How do you handle a long task without making the client wait?

Return `202 Accepted` with a job ID right away, store the job state, and run the work in a background worker. The client then polls a status endpoint or receives a webhook. `BackgroundTasks` alone is not enough for this, because a restart or crash loses the job.

## 66: What is StreamingResponse used for?

It sends a response in chunks as the data becomes available, so the server does not need to build the whole body first. It is useful for large files, exports and generated text. You pass a generator or async generator and a `media_type`.

```python
from fastapi.responses import StreamingResponse


@app.get("/export")
async def export():
    async def rows():
        for i in range(3):
            yield f"row {i}\n"

    return StreamingResponse(rows(), media_type="text/plain")
```

## 67: How do you handle one custom exception across the whole app?

Define an exception class, then register a handler with `@app.exception_handler(YourError)`. The handler receives the request and the exception and returns a `Response`. This keeps the error format the same across all routes.

```python
class PaymentError(Exception):
    def __init__(self, reason: str):
        self.reason = reason


@app.exception_handler(PaymentError)
async def payment_error_handler(request: Request, exc: PaymentError):
    return JSONResponse(status_code=402, content={"reason": exc.reason})
```

## 68: How do you change the default 422 error format?

Register a handler for `RequestValidationError` from `fastapi.exceptions`. Your handler can rebuild the JSON body while still returning 422. The default handler is replaced for the whole app.

## 69: When do you return a JSONResponse instead of raising HTTPException?

Raise `HTTPException` when you want the standard `{"detail": ...}` error shape. Return a `JSONResponse` when you need a custom body or headers for a response that is not really an error, or when a custom error format is required. Both produce a normal HTTP response.

## 70: How do you set a response header from inside a route?

Declare a parameter typed as `Response` from `fastapi`. FastAPI passes a response object that you can change, and the headers you set are merged into the final response.

```python
from fastapi import Response

@app.get("/data")
def get_data(response: Response):
    response.headers["X-Cache"] = "miss"
    return {"ok": True}
```

## 71: How do you write a WebSocket endpoint?

Use `@app.websocket("/ws")` on an async function that takes a `WebSocket` parameter. Call `await websocket.accept()`, then loop on `receive_text` or `send_text`. Catch `WebSocketDisconnect` to clean up when the client leaves.

```python
from fastapi import WebSocket, WebSocketDisconnect


@app.websocket("/ws")
async def chat(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            message = await websocket.receive_text()
            await websocket.send_text(f"echo: {message}")
    except WebSocketDisconnect:
        pass
```

## 72: How do you accept several uploaded files?

Declare the parameter as `list[UploadFile]`. The client sends multiple parts with the same field name in a `multipart/form-data` request.

```python
@app.post("/uploads")
async def upload_many(files: list[UploadFile]):
    return {"names": [f.filename for f in files]}
```

## 73: How do you override a dependency in tests?

Set an entry in `app.dependency_overrides`, keyed by the original dependency function, and point it to a test version. Clear the dictionary after the test. This is how you swap a real database session for a test session without changing route code.

```python
def override_get_session():
    yield test_session


app.dependency_overrides[get_session] = override_get_session
```

## 74: How do you test async endpoints?

Use `httpx.AsyncClient` with `ASGITransport` and run it inside an async test. The `TestClient` class works for sync tests, but an async client keeps the test inside the same event loop as the app.

```python
import httpx
import pytest


@pytest.mark.anyio
async def test_root():
    transport = httpx.ASGITransport(app=app)
    async with httpx.AsyncClient(transport=transport, base_url="http://test") as client:
        response = await client.get("/")
    assert response.status_code == 200
```

## 75: Why should you avoid blocking calls inside async def routes?

An `async def` route runs on the event loop, which handles every connection in that worker. A blocking call, such as `time.sleep`, a synchronous HTTP client or a slow CPU loop, freezes the loop until it finishes. Use an async library, or change the route to `def` so FastAPI runs it in a thread.

## 76: How do you use SQLAlchemy with FastAPI?

Create an engine and a session factory once at module level or in the lifespan. Then write a dependency that yields a session per request and closes it in `finally`. Route functions take the session through `Depends`. Use SQLAlchemy 2.0 style with `select()` and `session.scalars()`.

## 77: What is a connection pool, and why does it matter for a FastAPI app?

A pool keeps a set of open database connections so requests can reuse them instead of connecting each time. If each request creates its own engine, you get many pools and quickly run out of database connections. Create one engine per process, set the pool size on that engine, and make sure sessions are always closed.

## 78: How do you use Alembic with FastAPI?

Alembic is the migration tool that pairs with SQLAlchemy. You run `alembic init`, point `env.py` at your metadata, and generate revisions with `alembic revision --autogenerate -m "message"`. Apply them with `alembic upgrade head`. FastAPI itself does not manage schema changes.

## 79: How do you use Jinja2 templates in FastAPI?

Create a `Jinja2Templates` object from `fastapi.templating` with the folder path, then return `templates.TemplateResponse` with the template name and a context dict. The context must include `request` so the template can build URLs.

```python
from fastapi import Request
from fastapi.responses import HTMLResponse
from fastapi.templating import Jinja2Templates

templates = Jinja2Templates(directory="templates")


@app.get("/page", response_class=HTMLResponse)
def page(request: Request):
    return templates.TemplateResponse(request, "page.html", {"name": "Ana"})
```

## 80: How do you serve static files?

Mount `StaticFiles` from `fastapi.staticfiles` at a path with `app.mount`. Files in the directory are served under that path.

```python
from fastapi.staticfiles import StaticFiles

app.mount("/static", StaticFiles(directory="static"), name="static")
```

## 81: How do you add gzip compression?

Add Starlette's `GZipMiddleware` with `app.add_middleware`. You can set `minimum_size` so that very small responses are sent without compression.

## 82: How do you redirect HTTP traffic to HTTPS or limit accepted hosts?

Use `HTTPSRedirectMiddleware` to redirect plain HTTP to HTTPS, and `TrustedHostMiddleware` to reject requests whose `Host` header is not on your list. Both come from Starlette and are added with `app.add_middleware`.

## 83: How do you rate limit an endpoint?

FastAPI does not ship a rate limiter. Common choices are a library such as `slowapi`, a rule in the reverse proxy such as nginx or a cloud gateway, or a custom dependency that counts requests in Redis. For multi-process deployments, the counter must live in a shared store, not in memory.

## 84: How do you hide a field from the response but keep it for internal use?

Do not include it in the response model. A separate response schema is the safest approach, because it fails closed: a new field on the database model does not leak into the response unless you add it to the schema.

## 85: How do you accept a JSON body that is a plain list?

Annotate the parameter with `list[Item]`. FastAPI expects a JSON array and validates each element.

```python
@app.post("/items/bulk")
def bulk_create(items: list[Item]):
    return {"count": len(items)}
```

## 86: What does Body(embed=True) do?

It wraps a single body parameter in a key named after the parameter. Without it, a body of type `Item` is the JSON object itself. With `item: Item = Body(embed=True)`, the client must send `{"item": {...}}`. This is useful when you have several body parameters and want clear keys.

## 87: How do you combine several body parameters?

Declare several parameters with models or `Body`. FastAPI expects a JSON object with one key per parameter, unless only one model is given without `embed`. Each part is validated separately, and the 422 error points to the right key.

## 88: How do you use a discriminated union in a request body?

Use a `Union` of models with a shared literal field, and set `Field(discriminator="kind")` on the annotated type. Pydantic reads the discriminator value and picks the matching model, which gives faster validation and clearer errors than trying every model in turn.

```python
from typing import Annotated, Literal, Union
from pydantic import BaseModel, Field


class Card(BaseModel):
    kind: Literal["card"]
    number: str


class Bank(BaseModel):
    kind: Literal["bank"]
    iban: str


Payment = Annotated[Union[Card, Bank], Field(discriminator="kind")]
```

## 89: How do you document possible error responses?

Pass `responses` to the decorator. Each key is a status code, and the value can include a `description` and a `model`. The docs then show those error shapes next to the success response.

```python
@app.get("/items/{item_id}", responses={404: {"description": "Item not found"}})
def read_item(item_id: int):
    ...
```

## 90: How do you organize a larger FastAPI project?

Group code by feature, with one folder per domain. Each folder has its own router, schemas, services and models. The main file creates the app, sets the lifespan and includes the routers. This keeps each module small and makes routers easy to test in isolation.

## 91: What is an application factory?

It is a function, often named `create_app`, that builds and returns a configured `FastAPI` instance. Tests call it with different settings, and production calls it once. It avoids import-time side effects, such as connecting to a database just because a module was imported.

## 92: How do you change the URL where the docs appear?

Pass `docs_url`, `redoc_url` or `openapi_url` to the `FastAPI` constructor. Set one to `None` to turn that page off entirely, which is common in production.

## 93: How do you add descriptions for tags in the docs?

Pass `openapi_tags` to the `FastAPI` constructor. It is a list of dicts with a `name` and a `description` for each tag, and Swagger UI shows the description above the group.

## 94: How do you use the Literal type for a path parameter?

Annotate the path parameter with `Literal`, or with an `Enum` subclass. FastAPI validates the value and rejects any other choice with a 422 error, and the docs list the allowed values.

## 95: What is the difference between a required parameter and an optional one?

A parameter with no default is required, so a missing value gives a 422 error. A parameter with a default, including `None`, is optional. With `Annotated`, you can mark a parameter as required by leaving the default out of the `Query` or `Header` call.

## 96: How do you pass the same settings object to many dependencies?

Create one settings instance at import time or inside `lru_cache`, and write a small dependency that returns it. Then use `Annotated` with `Depends` in each route. Tests can override that dependency with a different settings object.

```python
from functools import lru_cache
from typing import Annotated
from fastapi import Depends


@lru_cache
def get_settings() -> Settings:
    return Settings()


SettingsDep = Annotated[Settings, Depends(get_settings)]
```

## 97: How do you read the client IP address behind a proxy?

Run Uvicorn with proxy headers trusted, using `--proxy-headers` and the `--forwarded-allow-ips` option, so `request.client.host` reflects the `X-Forwarded-For` value set by the proxy. Only trust headers from proxies you control, or clients can fake their address.

## 98: How do you return a plain text or HTML response?

Return `PlainTextResponse` or `HTMLResponse` from `fastapi.responses`, or set `response_class` on the decorator. The `response_class` setting also decides the media type shown in the docs.

```python
from fastapi.responses import HTMLResponse


@app.get("/hello", response_class=HTMLResponse)
def hello():
    return "<h1>Hello</h1>"
```

## 99: How do you log requests and responses?

Use Python's `logging` module. Configure it once at startup, add a middleware that logs method, path, status and duration, and keep request bodies out of logs unless you have scrubbed them. Uvicorn has its own access log, which you can configure with `--log-config`.

## 100: How do you write a unit test for a dependency on its own?

Call the dependency function directly with the arguments it needs, and pass in a fake for anything it uses. Since FastAPI dependencies are plain functions, you do not need an HTTP request for this. Use `dependency_overrides` only when you want to test a route with the dependency swapped out.

# Advanced Questions (101-150)

## 101: Walk through what happens to a request from arrival to response.

The ASGI server parses the HTTP request and passes it to Starlette. Middleware runs first, then the router matches the path and method. FastAPI resolves the dependency tree, reads path, query, header, cookie and body values, and validates them with Pydantic. It calls your function, converts the return value through the response model, and serializes it. Any exception raised along the way goes to an exception handler that builds the error response.

## 102: How does FastAPI decide where each parameter comes from?

When the route is registered, FastAPI inspects the function signature. A name that appears in the path becomes a path parameter. A parameter with an explicit marker such as `Header` or `Cookie` uses that source. A scalar type with no marker becomes a query parameter. A Pydantic model, or a parameter marked `Body`, becomes the request body. This analysis happens once at startup, not on every request.

## 103: How is the dependency graph built and cached?

FastAPI builds a tree of dependant objects for each route when the route is registered. At request time it walks the tree, calls each dependency once, and stores results in a per-request cache keyed by the dependency callable. The cache lives only for that request, so a dependency that reads a database is not shared between requests unless you design it that way.

## 104: How does FastAPI run a plain def function?

It calls the function through AnyIO's `to_thread.run_sync`, which runs it in a worker thread from a thread pool. The default limit for these threads is 40. When that limit is reached, new sync calls wait in a queue, so a burst of slow sync endpoints can starve the rest of the app.

## 105: How do you change the thread pool size for sync code?

Use AnyIO's default thread limiter in the lifespan or at startup:

```python
import anyio
from contextlib import asynccontextmanager


@asynccontextmanager
async def lifespan(app):
    limiter = anyio.to_thread.current_default_thread_limiter()
    limiter.total_tokens = 100
    yield
```

Raise the limit only if the work is really I/O bound. Threads that run CPU-heavy Python code still share the GIL and will not run faster.

## 106: Why is a blocking call in an async route so harmful?

The event loop runs all coroutines in one thread. A blocking call such as `requests.get`, a large `json.loads` or a `time.sleep` stops every other coroutine in that worker until it returns. Latency spikes for unrelated endpoints, and health checks can time out. Move the blocking work to a thread with `await asyncio.to_thread(...)` or use an async client.

## 107: How does a yield dependency interact with the response?

FastAPI runs the code after `yield` as part of the request lifecycle. The exact timing has changed between FastAPI versions, and it also changes whether an exception raised in a dependency reaches the exception handlers. Check the docs for your version before you rely on the order. In practice, keep cleanup code simple and do not start long work in it.

## 108: How does the ASGI lifespan protocol work?

The server sends a `lifespan.startup` message when it starts, and the app replies once startup is done. On shutdown it sends `lifespan.shutdown`. The lifespan context manager is FastAPI's wrapper around these messages. If startup raises an exception, the server does not begin accepting traffic.

## 109: Why do many production setups use Gunicorn with Uvicorn workers?

Uvicorn is a good single-process ASGI server, but it has no process supervisor. Gunicorn manages a set of worker processes, restarts crashed workers and handles graceful reloads, and it runs Uvicorn's worker class for the async part. Newer setups often run Uvicorn directly with `--workers`, or use a platform that handles process management for you.

## 110: What belongs in a production deployment of a FastAPI app?

Run the app behind a reverse proxy such as nginx, Caddy or a cloud load balancer that terminates TLS. Use several worker processes sized to the CPU count, and set proxy header trust correctly. Use environment variables for secrets, turn off the docs routes if the API is private, and add health and readiness endpoints. Ship logs to stdout in a structured format.

## 111: What is root_path, and when do you need it?

`root_path` is the public path prefix when the app is served under a sub-path, such as `https://example.com/api`, and the proxy strips that prefix before forwarding. Setting it lets the generated docs and redirects use the correct URLs. You can pass it to `FastAPI(root_path=...)` or to Uvicorn with `--root-path`.

## 112: How do OAuth2 scopes work with Security?

`Security` works like `Depends` but also takes a list of scopes. FastAPI passes a `SecurityScopes` object to the dependency, which contains the scopes required by the route. The dependency checks that the token's scopes cover them, and raises 403 if they do not. Scopes are declared on the route, so the docs show them too.

```python
from fastapi import Security
from fastapi.security import SecurityScopes


async def get_user(security_scopes: SecurityScopes, token: str = Depends(oauth2_scheme)):
    required = " ".join(security_scopes.scopes)
    ...


@app.get("/reports")
async def reports(user=Security(get_user, scopes=["reports:read"])):
    return {"user": user}
```

## 113: Why should you avoid storing JWTs in localStorage?

Anything in `localStorage` can be read by any script on the page, so a single cross-site scripting bug leaks the token. An `httpOnly` cookie cannot be read by JavaScript, which lowers that risk, but cookies bring CSRF risk, so they need `SameSite` settings and CSRF checks on state-changing requests. Pick the storage model deliberately and document it.

## 114: How do you protect a cookie-authenticated API against CSRF?

Set `SameSite=Lax` or `Strict` on the session cookie, and require a custom header or a CSRF token on unsafe methods such as POST, PUT and DELETE. Do not rely on the method alone, because a simple form post can still send cookies. Also check the `Origin` header for state-changing routes where you can.

## 115: How do you avoid SQL injection in FastAPI?

Pass values as bound parameters through SQLAlchemy or your driver, never by building SQL strings with f-strings. The ORM and query builder handle escaping for you. Pydantic validation is not a substitute, because the value is still a string when it reaches the database.

## 116: How do you limit request body size?

FastAPI does not set a body size limit that you can change in the route. Enforce the limit at the reverse proxy, such as `client_max_body_size` in nginx, and add a check in middleware that reads `Content-Length` and rejects oversized requests. Remember that `Content-Length` can be missing, so the middleware must also count bytes while reading the stream.

## 117: How would you design pagination for a large collection?

Offset pagination, such as `?skip=100&limit=20`, is simple but gets slow on big tables and can skip or repeat rows when data changes. Cursor pagination uses the last seen key, such as `?after_id=123`, and performs well with an index. Return a `next_cursor` field and document how clients use it. Cap `limit` with `Query(le=100)`.

## 118: How do you make a POST endpoint safe to retry?

Accept an `Idempotency-Key` header and store the key with the result of the first request. When the same key arrives again, return the saved response instead of creating a second record. Store keys with an expiry and scope them to the user, so one client cannot reuse another client's keys.

## 119: How do you stream data from a slow source without blocking the event loop?

Write an async generator that awaits each chunk from an async source, and return it in a `StreamingResponse`. If the source is a sync generator, FastAPI can iterate it in a thread, but it is still a sync call and counts against the thread pool. Keep an eye on client disconnects, because the generator should stop when the client leaves.

## 120: Pydantic validation costs CPU. How do you reduce it on hot paths?

Use fewer nested models, avoid validating data you already trust, and reuse a `TypeAdapter` instead of building validators on each call. For output, you can return data that is already in the right shape and set a `response_model` that matches it. Measure first, because validation is usually a small part of the total request time.

## 121: How do you speed up JSON responses?

Use `ORJSONResponse` from `fastapi.responses` as the default response class, which requires the `orjson` package. Set it with `FastAPI(default_response_class=ORJSONResponse)`. It serializes faster than the standard encoder for many payloads. Verify the output matches what clients expect, especially for dates and floats.

## 122: How do you cache responses?

Use HTTP caching with `Cache-Control` and `ETag` headers so browsers and proxies can reuse responses. For server-side caching, put a Redis or in-memory cache in a dependency, and key entries by the full request. Decide how writes invalidate cached data, because stale reads are the usual bug.

## 123: How do you version an API?

Common options are a URL prefix such as `/v1`, implemented with one router per version, or a custom header. URL versions are easy to see and route. Keep shared logic in services so the versions only differ in their schemas and routes. Avoid copying whole modules per version.

## 124: How do you generate a client from the OpenAPI schema?

Export `/openapi.json` and feed it to a generator such as `openapi-generator` or `@hey-api/openapi-ts`. Generated clients stay in sync with your models. Pin the generator version in CI and check the generated code into a package that consumers import, so changes are visible in review.

## 125: How do you customize the OpenAPI schema?

Override `app.openapi` with a function that calls `fastapi.openapi.utils.get_openapi`, then edits the returned dict. You can add security schemes, servers or extra metadata. Cache the result so the schema is built once, not on every request to `/openapi.json`.

## 126: How do you keep in-memory state consistent across several workers?

You generally cannot. Each worker process has its own memory, so a dict in one worker is invisible to the others. Put shared state, such as rate limit counters, sessions or job status, in an external store like Redis or the database. Use in-memory state only for data that is safe to lose or that is read-only after startup.

## 127: How does graceful shutdown work?

On SIGTERM, Uvicorn stops accepting new connections and waits for in-flight requests to finish, up to a timeout you can set. The lifespan shutdown code runs after that. Set the timeout to match your orchestrator's grace period, so the process is not killed mid-request. Long-lived WebSocket and streaming connections need explicit handling, because they may not finish on their own.

## 128: How do you add request IDs and tracing?

Write middleware that reads an incoming `X-Request-ID` header or generates one, stores it in a `contextvars.ContextVar`, and adds it to the response headers. Logging filters read the variable, so every log line carries the ID. For distributed tracing, use OpenTelemetry's FastAPI instrumentation, which creates spans for each request automatically.

## 129: How do you use OpenTelemetry with FastAPI?

Install the OpenTelemetry SDK and the FastAPI instrumentation package, configure an exporter in the lifespan or at startup, and call the instrumentation on your app. Each request becomes a span with HTTP attributes, and outbound calls made with instrumented clients join the same trace. Keep sampling rates in mind, because full tracing of high-traffic services is costly.

## 130: How do you set timeouts on calls to other services?

Set timeouts on the HTTP client itself. With `httpx`, pass `timeout=` when you create the `AsyncClient`, and override it per call if needed. For async work that must end by a deadline, wrap it with `asyncio.wait_for`. A missing timeout on an outbound call can tie up a worker for minutes during an outage.

## 131: How do you add retries to outbound calls?

Use a library such as `tenacity`, or implement retries with exponential backoff and jitter. Retry only idempotent operations, such as GET requests or calls that carry an idempotency key. Cap the total time, and log each attempt, so retries do not hide a failing dependency.

## 132: What is the risk of creating a new httpx client or database engine per request?

Each new client or engine creates its own connection pool and sockets, so you pay for TLS handshakes and connection setup on every request. Under load this exhausts file descriptors and database connections. Create these objects once in the lifespan and reuse them through `app.state` or a dependency.

## 133: How do you handle work that must finish even if the client disconnects?

The request handler may be cancelled when the client disconnects, depending on the server and the code path. Start the work as a background job in a queue or a task that is not tied to the request, store its status, and return a job ID. Do not rely on `BackgroundTasks` for work that must not be lost.

## 134: How do you avoid N+1 queries in a FastAPI app?

Load related rows in one query with `selectinload` or `joinedload` in SQLAlchemy, or write a single query that joins the tables. Look at the SQL the ORM emits in development, and add a test that counts queries for critical endpoints. FastAPI does not change database access patterns, so this stays your job.

## 135: How would you benchmark a FastAPI service?

Use a load tool such as `k6`, `locust` or `wrk` against a production-like deployment, with a realistic payload and database. Measure throughput, p95 and p99 latency, and error rate, and watch CPU, memory and connection counts. Test one change at a time, because a single benchmark run can be noisy.

## 136: Why might a FastAPI endpoint be slower than expected?

Common causes are blocking calls in `async def`, N+1 database queries, missing indexes, large response bodies that are serialized slowly, synchronous logging to slow disks, and a small thread pool that sync routes share. Profile first with a sampling profiler such as `py-spy`, and check the database query plan before you change code.

## 137: How does dependency injection help with testing compared with global singletons?

Dependencies are passed into routes as arguments, so tests can replace them through `dependency_overrides`. A global singleton, such as a module-level client created on import, cannot be swapped easily and tends to make tests share state. Keep construction in the lifespan or in dependency functions to make the swap possible.

## 138: What is the risk of using a database session inside a background task?

The session from the request dependency may be closed when the response is sent, so using it in a background task can fail with a closed session error. Create a new session inside the background task, or pass only plain values such as IDs into the task. Treat the task as a separate unit of work.

## 139: A service returns 500 errors under load with "too many connections". What do you check?

First look at the pool settings and whether engines are created per request. Then check that every session is closed, including in error paths, and that yield dependencies use `try` and `finally`. Count open connections on the database side and compare them with the sum of pool sizes across all workers, since each worker has its own pool.

## 140: A team wants to move a Flask app to FastAPI. How do you approach it?

Start with the routes that change least, and run both apps behind the same proxy. Map Flask blueprints to `APIRouter`, request parsing to type-hinted parameters, and marshmallow or hand-written checks to Pydantic models. Move shared state into the lifespan. Write tests against the existing behavior first, so you can prove the migration did not change responses.

## 141: How would you call an external API with retries, timeouts and a shared client?

Create one `httpx.AsyncClient` in the lifespan with a default timeout and connection limits. Wrap calls in a service function that uses `tenacity` for retries on timeouts and 5xx responses, and that does not retry 4xx responses. Expose the service through a dependency, so routes stay small and tests can replace it.

## 142: How do you accept a very large file upload without running out of memory?

`UploadFile` spools large uploads to disk, so you can read it in chunks instead of all at once. Read with `await file.read(chunk_size)` in a loop, and write each chunk to object storage or disk. Enforce a size limit as you read, and reject the request once it is over the limit.

## 143: How do you mix sync and async code safely in one app?

Use `async def` for routes that call async libraries, and `def` for routes that call sync libraries, so FastAPI runs them in threads. For a sync helper inside an async route, call it with `await asyncio.to_thread(helper, arg)`. Do not call `asyncio.run` inside a running app, because the event loop is already running.

## 144: How would you design a multi-tenant API?

Resolve the tenant from the token or a subdomain in a dependency, and pass the tenant ID into every service call. Every query filters by tenant, and you can enforce this in the ORM layer or with database row-level security. Test with two tenants to prove one cannot read the other's data, because a missed filter is the most common bug in this design.

## 145: A team reuses one Pydantic model for database rows and API responses. What is the risk?

Adding a field to the model, such as `password_hash` or `is_admin`, can expose it in every response that uses the model. Separate models for input, output and storage make the response shape explicit. The cost is some duplication, which is worth it for anything that handles user data.

## 146: How do you prevent mass assignment on update endpoints?

Accept only the fields a client may change, in an input model that lacks sensitive fields such as `role` or `owner_id`. Then update the record with `model_dump(exclude_unset=True)` from that model. Do not pass a full database row or a generic dict from the request to the ORM.

## 147: What do you check when validating a JWT in FastAPI?

Verify the signature with a pinned algorithm list, such as `algorithms=["HS256"]`, so the token cannot choose a weaker one. Check `exp`, `nbf`, `iss` and `aud`, and reject tokens with missing claims. Keep signing keys in a secret store, rotate them, and use short token lifetimes with a refresh flow.

## 148: Should you put authentication in middleware or in a dependency?

A dependency is usually better. It runs only on routes that declare it, it appears in the OpenAPI docs, it can return the user object to the route, and it is easy to override in tests. Middleware runs for every request, which suits cross-cutting concerns such as request IDs or CORS, but it cannot easily pass the user to a route.

## 149: A client gets 422 errors after a release, but the body looks correct. What do you check?

Check the `Content-Type` header first, because a JSON body sent as form data or as `text/plain` is not parsed as JSON. Compare the error `loc` values, which name the field and the source. Then check whether the model changed, such as a field that became required or a renamed alias. The OpenAPI schema from the old and new versions makes this comparison easy.

## 150: When would you choose FastAPI over Django for a new project?

FastAPI suits API-first services, async I/O heavy workloads, and teams that want typed contracts and generated docs. Django fits projects that need an admin site, a built-in ORM with migrations, auth and forms out of the box. Both can serve APIs well, so choose by what the project needs most. Mixing them is also possible, with Django for the admin and FastAPI for high-volume endpoints.
