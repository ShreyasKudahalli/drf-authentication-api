# Authentication API

This document describes the authentication endpoints currently configured by the
project. The API base path is `/api/auth/`; for a local development server, use
`http://127.0.0.1:8000/api/auth/`.

All request and response bodies use JSON. No endpoint currently accepts query
parameters or path parameters. The `/admin/` route is Django's administrative
interface, not part of this REST API.

## Authentication and conventions

- Public endpoints: registration, login, and token refresh.
- Protected endpoints: current-user profile and profile update. Send
  `Authorization: Bearer <access-token>`.
- Access tokens last 15 minutes. Refresh tokens last 7 days. Refresh requests
  rotate the refresh token; use the newly returned refresh token for subsequent
  refreshes.
- Unsupported HTTP methods return `405 Method Not Allowed`.
- Validation errors generally return `400 Bad Request`; protected requests
  without valid authentication are rejected.

## Endpoints

### Register

`POST /api/auth/register/`

Creates a user. No authentication is required.

| JSON field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `username` | string | Yes | Must be unique; maximum 150 characters. |
| `email` | string | Yes | Must be a valid email address and unique. |
| `password` | string | Yes | At least 8 characters. The registration serializer does not run Django's additional password-strength validators. |
| `phone` | string | No | Maximum 15 characters; may be empty. |

Example request:

```json
{
  "username": "alex",
  "email": "alex@example.com",
  "password": "example-pass-123",
  "phone": "+15551234567"
}
```

Success: `201 Created`.

```json
{
  "message": "User registered successfully",
  "user": {
    "id": 1,
    "username": "alex",
    "email": "alex@example.com",
    "phone": "+15551234567"
  }
}
```

The password is write-only and is not included in the response.

### Login

`POST /api/auth/login/`

Exchanges credentials for an access and refresh token. No authentication is
required.

| JSON field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `username` | string | Yes | Must match an existing account. |
| `password` | string | Yes | Must match the account password. |

Example request:

```json
{
  "username": "alex",
  "password": "example-pass-123"
}
```

Success: `200 OK`, with `access` and `refresh` JWT strings in the response.
Incorrect or missing credentials return `400 Bad Request`.

### Current user

`GET /api/auth/me/`

Returns the authenticated user's profile. No query or body parameters are used.
Requires `Authorization: Bearer <access-token>`.

Success: `200 OK`.

```json
{
  "id": 1,
  "username": "alex",
  "email": "alex@example.com",
  "phone": "+15551234567"
}
```

### Refresh access token

`POST /api/auth/token/refresh/`

Obtains a new access token using a valid refresh token. No authentication header
is required.

| JSON field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `refresh` | string | Yes | A valid, unexpired refresh JWT. |

Example request:

```json
{
  "refresh": "<refresh-token>"
}
```

Success: `200 OK`, returning a new `access` token and, with token rotation
enabled, a replacement `refresh` token. An invalid, expired, or missing token is
rejected.

### Update profile

`PATCH /api/auth/profile/update/`

Updates fields on the authenticated user's profile. Requires
`Authorization: Bearer <access-token>`. All fields are optional because this is
a partial update; submit at least one field to make a change.

| JSON field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `username` | string | No | Must be unique; maximum 150 characters. |
| `email` | string | No | Must be a valid email address and unique. |
| `phone` | string | No | Maximum 15 characters; may be empty. |

Example request:

```json
{
  "phone": "+15559876543"
}
```

Success: `200 OK`, with a `message` and the updated user fields. Invalid field
values, including a username or email already used by another account, return
`400 Bad Request`.

## Endpoint test parameters

Use an isolated test database and create users through the registration API or
the project's user model. Do not depend on the checked-in development database.
For protected endpoint tests, first obtain an access token from login and send
it as a Bearer token.

| Endpoint | Test case | Parameters / setup | Expected result |
| --- | --- | --- | --- |
| `POST /register/` | Valid registration | Unique username `api_test_user`, email `api-test@example.com`, password `valid-pass-123`, phone `+15551230000` | `201`; user fields returned, password omitted. |
| `POST /register/` | Missing required field | Omit `email` (also test missing `username` and `password`) | `400`; field validation error. |
| `POST /register/` | Password too short | Password `short7` | `400`; password minimum-length error. |
| `POST /register/` | Invalid email | Email `not-an-email` | `400`; email validation error. |
| `POST /register/` | Duplicate account data | Reuse an existing username or email | `400`; uniqueness validation error. |
| `POST /register/` | Phone over maximum | Phone with 16 characters | `400`; maximum-length validation error. |
| `POST /login/` | Valid credentials | Existing username and matching password | `200`; response contains `access` and `refresh`. |
| `POST /login/` | Wrong password | Existing username and an incorrect password | `400`; invalid-credentials error. |
| `POST /login/` | Missing credentials | Omit `username` or `password` | `400`; required-field error. |
| `GET /me/` | Authenticated request | Header `Authorization: Bearer <valid-access-token>` | `200`; returns the token owner's `id`, `username`, `email`, and `phone`. |
| `GET /me/` | No/invalid token | Omit the header or send an invalid/expired access token | Rejected as unauthenticated. |
| `POST /token/refresh/` | Valid refresh token | JSON `{"refresh":"<valid-refresh-token>"}` from login | `200`; new access token and rotated refresh token returned. |
| `POST /token/refresh/` | Missing/invalid token | Omit `refresh` or supply an invalid/expired token | Rejected; no usable access token returned. |
| `PATCH /profile/update/` | Update one field | Valid access token; JSON `{"phone":"+15559876543"}` | `200`; phone updated, other profile values retained. |
| `PATCH /profile/update/` | Update multiple fields | Valid access token; unique username/email and valid phone | `200`; supplied fields updated. |
| `PATCH /profile/update/` | Duplicate username/email | Valid access token; supply another user's username or email | `400`; uniqueness validation error. |
| `PATCH /profile/update/` | Invalid field value | Valid access token; invalid email or 16-character phone | `400`; field validation error. |
| `PATCH /profile/update/` | Unauthenticated request | Omit or invalidate the Bearer token | Rejected as unauthenticated. |

## Test request examples

Register:

```sh
curl -X POST http://127.0.0.1:8000/api/auth/register/ \
  -H "Content-Type: application/json" \
  -d "{\"username\":\"api_test_user\",\"email\":\"api-test@example.com\",\"password\":\"valid-pass-123\",\"phone\":\"+15551230000\"}"
```

Login:

```sh
curl -X POST http://127.0.0.1:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d "{\"username\":\"api_test_user\",\"password\":\"valid-pass-123\"}"
```

For `/me/` and profile update, replace `<access-token>` with the `access` value
from login:

```sh
curl http://127.0.0.1:8000/api/auth/me/ \
  -H "Authorization: Bearer <access-token>"
```

```sh
curl -X PATCH http://127.0.0.1:8000/api/auth/profile/update/ \
  -H "Authorization: Bearer <access-token>" \
  -H "Content-Type: application/json" \
  -d "{\"phone\":\"+15559876543\"}"
```

Refresh:

```sh
curl -X POST http://127.0.0.1:8000/api/auth/token/refresh/ \
  -H "Content-Type: application/json" \
  -d "{\"refresh\":\"<refresh-token>\"}"
```
