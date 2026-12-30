# Class 7 Books

সপ্তম শ্রেণির বই, বাংলা ও ইংলিশ ভার্শন।

A simple web app for Class 7 textbooks in Bangla and English versions, with an admin panel to manage the book list.

**Website:** https://alifdevx.github.io/class7-books/
**Android app:** [class7-books.apk](class7-books.apk)

## Admin panel (`admin.html`)

- Email and password login (Firebase Authentication)
- Add, edit, reorder and delete books for both versions
- Upload PDFs (up to 90 MB) to the [class7-pdf](https://github.com/alifdevx/class7-pdf) repository
- Save the book list to Cloud Firestore
- View ratings and feedback

## Main files

| File | Purpose |
|---|---|
| `index.html` | Home page |
| `reader.html` | Book reader |
| `admin.html` | Admin panel |
| `config.js` | Firebase config and default books |
| `manifest.webmanifest`, `sw.js` | Web app install and caching |

## Setup

1. Add your Firebase config to `config.js`.
2. In Firebase, enable Email/Password sign-in and create the admin user.
3. Set Firestore rules so that only the admin can change the book list.
4. In `admin.html`, set `OWNER` and `REPO` to your PDF repository.
5. Enable GitHub Pages for both repositories.

## GitHub token

PDF upload needs a fine-grained token with **Contents: Read and write** on the PDF repository only. Enter it in the admin panel when asked. It is kept in that browser only. Never commit it to the repository.
