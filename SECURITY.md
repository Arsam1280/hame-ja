

# HAMEJA Security Policy

## Security Principles

- Every user can access only authorized data.
- Users cannot edit or delete listings owned by others.
- Only administrators can approve or reject reported listings.
- Private profile information must be protected.
- Uploaded images must be validated.
- Database access requires secure authentication.

## Database Security

- Enable Row Level Security (RLS) on all user-related tables.
- Never expose secret API keys in frontend code.
- Validate user inputs on the server.
- Restrict administrative permissions.

## Reporting Vulnerabilities

Report security issues privately to the project owner.

Never publish private user information or security credentials.
