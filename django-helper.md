Django is a web framework that follows the MVT pattern:

M - Model
- Defines the data schema and handles database access (Django ORM).
- Encapsulates data-related logic (validation, query helpers, model methods).

V - View
- Receives HTTP requests, interacts with models, and returns HTTP responses.
- Implements the application/business logic for a request (functions or class-based views).

T - Template
- The presentation layer: HTML (or other formats) rendered with the Django template language.
- Responsible only for formatting output, not business logic.

Django's "View" maps to the controller role in MVC


Request and Response Objects:

- Get the HTTP method: `request.method`
- Query parameters: `request.GET.get('name')`  (note: `GET` is uppercase)
- Form data: `request.POST.get('field')`
- Uploaded files: `request.FILES['file']` or `request.FILES.get('file')`
- Other useful request attrs: `request.COOKIES`, `request.path`, `request.user`, `request.headers`, `request.META`

Response:
- Views return an `HttpResponse` (or subclass) instance.
- Common response attrs/methods: `response.status_code`, `response.content` (bytes), `response.headers`, `response.set_cookie(...)`, `response.delete_cookie(...)`

