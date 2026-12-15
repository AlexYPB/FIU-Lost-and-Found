# FIU Lost & Found

A web application developed for FIU's Fall 2026 Capstone 1 course by Week 8 Team 1. It provides a centralized platform for reporting found belongings, searching available listings, and verifying ownership before arranging their return. This is a student project, not an official FIU service.

## Features

- Browse and search found items through a responsive, FIU-inspired interface.
- Post found items with descriptions, locations, optional photos, and ownership verification questions.
- Claim items by answering the verification question correctly; successful claims reveal the finder's contact email and remove the item from available listings.
- Validate inputs, restrict photo uploads, and limit incorrect claim attempts.

## Technology Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js, Express, Multer
- **Database:** SQLite (better-sqlite3)
- **Testing:** Node.js built-in test runner

## Getting Started

Requires Node.js 22 or newer and npm.

```bash
git clone https://github.com/AlexYPB/FIU-Lost-and-Found.git
cd FIU-Lost-and-Found
npm install
npm run seed # Optional: populate three sample listings
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser. The SQLite database and uploads directory are created automatically. On a freshly seeded database, the backpack's verification answer is `Panther`.

## Architecture and Security

The frontend communicates with an Express REST API. SQLite stores item information and claim attempts; uploaded images are stored locally.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/items?q=` | Browse and search available items |
| GET | `/api/items/:id` | Retrieve an item and its verification question |
| POST | `/api/items` | Create a listing with an optional photo (multipart form) |
| POST | `/api/items/:id/claim` | Submit an ownership claim (JSON) |

Verification answers are normalized, salted, and hashed using scrypt. Answers and finder emails are excluded from public listing responses; the finder email is returned only after a successful claim. The system allows three incorrect attempts per email per item and prevents duplicate claims. Photo uploads are limited to 5 MB and supported JPEG, PNG, GIF, and WebP files, with file-signature checks.

## Testing

```bash
npm test
```

The automated suite contains 15 tests covering item creation, invalid inputs, photo uploads, search, API errors, ownership verification, and duplicate claims. All 15 passed during Sprint B testing. Manual browser testing also verified the posting, browsing, searching, and claiming workflow.

## Team and Contributions

| Member | Sprint A | Sprint B |
| --- | --- | --- |
| Alexis Pizarro Burgos | Homepage design and item listings | Frontend integration, polish, and functionality testing |
| Christian Armas Rodriguez | Database and ownership claims | Backend validation, security, error handling, and API testing |
| Eduardo Gutierrez | Posting form and photo uploads | Posting workflow, edge cases, and form improvements |

## Limitations and Future Work

The current application is a functional prototype intended for local use. Potential Capstone 2 improvements include FIU account authentication, stronger claim-abuse prevention, notifications, enhanced search filters, and production deployment.
