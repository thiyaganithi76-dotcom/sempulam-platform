# SEMPULAM - FIRESTORE DATABASE PLAN

## Existing Firebase Setup
- Firebase project: SEMPULAM Tamil
- Project ID: sempulam-tamil-platform
- Firestore database: (default)
- Authentication: Email/Password enabled
- Existing collection: siteSettings
- Existing document: siteSettings/general

## Existing Site Settings Fields
- Site Name: SEMPULAM
- Tagline: பெயல் நீர் போல் செந்தமிழ் தனில் இணைவீர்
- Language: Ta
- Slogan: மறைக்கப்பட்ட மறக்கப்பட்ட வரலாற்றின் வழித்தடம்

These existing fields must be preserved.

## Proposed Collections
The following are design proposals. They have NOT all been created yet.

1. siteSettings
2. siteSections
3. users
4. articles
5. media
6. weeklyIssues
7. newspaperPages
8. newspaperPlacements
9. books
10. courses
11. artists
12. advertisements
13. announcements

## General Data Standards
- Use stable document IDs.
- Use createdAt and updatedAt timestamps where applicable.
- Use isActive for configurable sections where appropriate.
- Use status fields for draft, review and published content.
- Use references or stable IDs for relationships.
- Keep content ownership and author information.
- Avoid duplicating large media files inside Firestore documents.

## siteSections
Suggested fields:
- name
- slug
- description
- parentId
- order
- isActive
- createdAt
- updatedAt

## users
Suggested fields:
- displayName
- email
- role
- isActive
- createdAt
- updatedAt

Authentication credentials must remain in Firebase Authentication, not in Firestore profile documents.

## articles
Suggested fields:
- title
- slug
- body
- summary
- sectionId
- authorId
- imageIds
- status
- publishedAt
- createdAt
- updatedAt

## weeklyIssues
Suggested fields:
- title
- issueNumber
- publicationDate
- pageCount
- status
- createdBy
- publishedAt

## newspaperPages
Suggested fields:
- issueId
- pageNumber
- pageTitle
- layoutType
- status

## newspaperPlacements
Suggested fields:
- issueId
- pageId
- articleId
- position
- size
- displayOrder

## books
Suggested fields:
- title
- author
- description
- category
- coverImage
- fileReference
- readingAccess
- downloadPermission
- status

Book upload and download must respect copyright and authorization.

## Important
- Do not create all proposed collections blindly.
- Finalize relationships and indexes before implementation.
- Review Firebase Storage requirements and costs before enabling bulk uploads.
- Apply secure Firestore Rules before allowing application access.
