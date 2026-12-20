# SEMPULAM - DATA RELATIONSHIPS

This document describes the proposed relationships between Firestore collections.
It is a design specification, not a database migration.

## 1. Site Settings
siteSettings
  -> general
Contains the platform name, tagline, slogan, language and global settings.

Preserve existing fields and add future fields without deleting existing data.

## 2. Sections
siteSections
  -> parent section
  -> child sections
  -> content records

Each section has a stable ID, Tamil name, optional description, parentId,
display order and active status.

## 3. Users and Roles
users
  -> Firebase Authentication UID
  -> role
  -> profile information

Roles proposed:
- superAdmin
- editor
- author
- mediaManager
- reader

Authentication passwords must never be stored in Firestore.

## 4. Articles and News
articles
  -> sectionId
  -> authorId
  -> media references
  -> publication status

An article may be assigned to a section and may be placed in a weekly newspaper issue.

## 5. Media
media
  -> storage reference
  -> media type
  -> caption
  -> uploadedBy
  -> usage permissions

Actual image and video files should be stored in an appropriate storage service.
Firestore should store metadata and references, not large file contents.

## 6. Weekly Newspaper
weeklyIssues
  -> newspaperPages
  -> newspaperPlacements
  -> articles
  -> media

A weekly issue contains an editable number of pages.

Each page belongs to one issue.

Each placement connects an article or content block to a page and stores:
- content reference
- position
- size
- display order
- layout configuration

The newspaper must render as a designed page layout, not merely as an article list.

## 7. Digital Library
books
  -> category / section
  -> author metadata
  -> cover media
  -> file reference
  -> reading and download permissions

Only authorized books may be downloadable.
Copyright and permission status must be reviewed before publication.

## 8. Education
courses
  -> education section
  -> grade
  -> subject or stream
  -> learning materials
  -> model papers

The Grade 12 streams are Arts, Commerce, Science, Mathematics and Information Technology.

## 9. Artists
artists
  -> profile
  -> creative works
  -> media references

## 10. Advertisements and Announcements
advertisements
  -> advertiser information
  -> media
  -> display period
  -> placement
  -> approval status

announcements
  -> author
  -> content
  -> publication status

## 11. Publication Status
Content should support appropriate lifecycle states:
- draft
- inReview
- approved
- published
- archived

Only authorized roles may approve or publish content.

## 12. Important Implementation Rules
- Prefer stable document IDs and explicit references.
- Avoid duplicating large content across documents.
- Design indexes around actual queries.
- Use timestamps consistently.
- Validate references and permissions in trusted application logic and security rules.
- Do not assume that hiding an Admin Panel button provides security.
- Test Firestore Rules before application access is enabled.

## 13. Pending Design Decisions
- Final document schemas and field types.
- Newspaper layout coordinate system.
- Media storage and billing.
- Book reading and download authorization.
- Search strategy.
- Retention and archival policy.
