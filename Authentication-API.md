# Authentication API

## Overview

This module provides user registration and email verification functionality for both **startup** and **investor** roles.

## Endpoints

### 1. User Registration

**Endpoint:** `POST /api/auth/register/`

**Description:** Register a new user account with role-specific profile creation.

#### Request Body

**Common fields (required for all roles):**
- `email` (string, required): User's email address
- `password` (string, required): Password (must meet Django password validation rules)
- `role` (string, required): User role - either `"startup"` or `"investor"`

**Startup-specific fields:**
- `company_name` (string, required): Company name
- `short_pitch` (string, optional): Brief company description
- `website` (string, optional): Company website URL
- `contact_phone` (string, optional): Contact phone number

**Investor-specific fields:**
- `investment_range_min` (decimal, required): Minimum investment amount
- `investment_range_max` (decimal, optional): Maximum investment amount

#### Examples

**Startup Registration:**
```json
POST /api/auth/register/
Content-Type: application/json

{
  "email": "alice@example.com",
  "password": "SecurePass123!",
  "role": "startup",
  "company_name": "Handmade Co",
  "short_pitch": "Woodwork & ceramics",
  "website": "https://example.com",
  "contact_phone": "+380123456789"
}
```

**Investor Registration:**
```json
POST /api/auth/register/
Content-Type: application/json

{
  "email": "bob@investor.com",
  "password": "SecurePass123!",
  "role": "investor",
  "investment_range_min": 10000.00,
  "investment_range_max": 100000.00
}
```

#### Success Response

**Status Code:** `201 Created`
```json
{
  "id": 123,
  "email": "alice@example.com",
  "detail": "Verification email sent."
}
```

#### Error Responses

**Validation Error** - `400 Bad Request`
```json
{
  "email": ["Enter a valid email address."],
  "password": ["This password is too short. It must contain at least 8 characters."]
}
```

**Missing Required Field** - `400 Bad Request`
```json
{
  "company_name": ["This field is required for startups"]
}
```
```json
{
  "investment_range_min": ["This field is required for investors"]
}
```

#### Password Requirements

Passwords must meet Django's default validation rules:
- At least 8 characters
- Not entirely numeric
- Not too similar to user information
- Not a commonly used password

---

### 2. Email Verification

**Endpoint:** `GET /api/auth/verify/<uid>/<token>/`

**Description:** Verify user's email address using the token sent via email.

#### Path Parameters

- `uid` (string): Base64-encoded user ID
- `token` (string): Verification token

#### Example
```bash
GET /api/auth/verify/MQ/abc123-def456/
```

#### Success Response

**Status Code:** `200 OK`
```json
{
  "detail": "Email verified successfully."
}
```

After successful verification:
- User's `is_active` status is set to `true`
- User's `is_verified` status is set to `true`
- User can now log in

#### Error Responses

**Invalid or Expired Token** - `400 Bad Request`
```json
{
  "detail": "Invalid or expired token."
}
```

**Invalid Verification Link** - `400 Bad Request`
```json
{
  "detail": "Invalid verification link."
}
```

---

## Security Features

### Anti-Enumeration Policy

This API implements a strict anti-enumeration approach to prevent attackers from discovering registered email addresses:

- **All registration attempts return HTTP 201** with identical messages
- Duplicate email registrations are silently ignored:
  - No new user is created
  - No verification email is sent
  - Response is identical to successful registration
- From the client's perspective, responses are indistinguishable

**Rationale:** This prevents attackers from determining which emails are registered by observing different response codes or messages.

**Trade-off:** Users won't know if they're already registered, but overall security is improved.

### Email Verification

- Users are created with `is_active=False` by default
- Verification email is sent automatically upon registration
- Users must verify their email before they can authenticate
- Verification tokens are single-use and expire after a period

---

## Testing

### Run All Tests
```bash
docker-compose exec backend python manage.py test apps.authentication
```

### Run Specific Test Cases
```bash
# Registration tests only
docker-compose exec backend python manage.py test apps.authentication.tests.RegistrationTestCase

# Email verification tests only
docker-compose exec backend python manage.py test apps.authentication.tests.EmailVerificationTestCase
```

### Test Coverage

The test suite covers:
- ✅ Successful startup registration
- ✅ Successful investor registration
- ✅ Password validation (weak passwords rejected)
- ✅ Email format validation
- ✅ Missing required fields
- ✅ Role-specific validation
- ✅ Duplicate email anti-enumeration
- ✅ Successful email verification
- ✅ Invalid tokens
- ✅ Invalid UIDs
- ✅ Non-existent users

---

## Email Configuration

### Development (Console Backend)

By default, emails are printed to the console for development:
```python
# settings.py
EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'
```

View emails in Docker logs:
```bash
docker-compose logs -f backend
```

### Main branch

configure SMTP settings in `.env`:
```env
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.sendgrid.net
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=apikey
EMAIL_HOST_PASSWORD=your_sendgrid_api_key
DEFAULT_FROM_EMAIL=noreply@yourdomain.com
FRONTEND_URL=https://yourdomain.com
```

---

## Models

### User
Custom user model with email as primary identifier.

**Fields:**
- `email` (EmailField, unique)
- `is_verified` (BooleanField, default=False)
- `username` (CharField, auto-generated from email)

### StartupProfile
One-to-one relationship with User.

**Fields:**
- `company_name` (CharField)
- `short_pitch` (TextField, optional)
- `website` (URLField, optional)
- `phone` (CharField, optional)
- `created_at` (DateTimeField)
- `updated_at` (DateTimeField)

### InvestorProfile
One-to-one relationship with User.

**Fields:**
- `investment_range_min` (DecimalField, optional)
- `investment_range_max` (DecimalField, optional)
- `industries_of_interest` (TextField, optional)
- `created_at` (DateTimeField)
- `updated_at` (DateTimeField)

---

## API Testing with Postman

### Register a Startup
```
 {
    "email": "startup@test.com",
    "password": "SecurePass123!",
    "role": "startup",
    "company_name": "Test Startup",
    "short_pitch": "Innovative solutions",
    "website": "https://test.com",
    "contact_phone": "+380123456789"
  }
```

### Register an Investor
```
{
    "email": "investor@test.com",
    "password": "SecurePass123!",
    "role": "investor",
    "investment_range_min": 50000,
    "investment_range_max": 500000
  }
```

### Verify Email
```bash
# Replace <uid> and <token> with values from verification email
curl http://localhost:8000/api/auth/verify/<uid>/<token>/
```

---

## Common Issues

### Issue: Verification email not received

**Solution:** Check Docker logs for email output:
```bash
docker-compose logs backend | grep -A 10 "Verify your email"
```

### Issue: "This field is required" for optional fields

**Solution:** Ensure role-specific required fields are provided:
- Startup: `company_name` is required
- Investor: `investment_range_min` is required

### Issue: Password validation errors

**Solution:** Ensure password meets requirements:
- Minimum 8 characters
- Mix of letters and numbers
- Not a common password

### Issue: Tests failing

**Solution:** Rebuild Docker container:
```bash
docker-compose down
docker-compose up --build -d
docker-compose exec backend python manage.py migrate
docker-compose exec backend python manage.py test apps.authentication
```
