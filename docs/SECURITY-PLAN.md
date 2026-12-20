# SEMPULAM - SECURITY PLAN

## Current Firestore Rule
The current default rule is:

    allow read, write: if false;

This denies all client reads and writes. Preserve this secure starting position until proper application rules are designed.

## Authentication
- Email and Password is the primary sign-in method.
- Google Sign-in may be added later.
- Never store passwords in Firestore.
- Protect account and session access.

## Authorization
- Public users may read only approved public content.
- Authenticated users may access permitted personal features.
- Authors may manage their own authorized drafts.
- Editors may manage permitted editorial content.
- Super Admin has privileged management access.

## Firestore Rules
- Deny access by default.
- Validate user identity and roles.
- Validate document fields and permitted changes.
- Protect administrative fields.
- Prevent unauthorized publication.
- Never use unrestricted public write access.

## Media Security
- Restrict upload permissions.
- Validate permitted file types and sizes.
- Protect private and unpublished media.
- Review copyright before publishing media and books.

## Secrets
- Never commit service-account private keys.
- Never publish passwords or private credentials.
- Keep deployment secrets outside source control.

## Before Production
- Test Firestore Rules.
- Test unauthorized access attempts.
- Review Firebase Storage Rules.
- Enable appropriate abuse protections.
- Review billing and usage limits.
- Consider Firebase App Check.

## Important
Security rules must be tested before deployment.
Do not replace the existing deny-all rule with public read/write access.
