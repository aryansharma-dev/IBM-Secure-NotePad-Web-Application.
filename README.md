
# Secure Notepad

A full-stack web application for creating and managing personal notes, with authentication handled through **IBM Cloud App ID**.

The project demonstrates a server-rendered EJS interface, an Express.js backend, MongoDB persistence, and an OAuth 2.0 / OpenID Connect authentication flow.

## Demo

[Watch the project demo](https://drive.google.com/file/d/1c6ENqH690exwF8dOUzNRsrlV1kZTf6wn/view?usp=drive_link)

## Features

- Sign-in flow integrated with IBM Cloud App ID.
- Authenticated access to note-management functionality.
- Create, read, update, and delete personal notes.
- Protected backend routes for note operations.
- MongoDB-backed note persistence.
- Server-rendered pages using EJS.
- Sign-out flow to end the user's authenticated session.

Authentication options such as social sign-in or multi-factor authentication depend on the IBM Cloud App ID instance configuration; they are not assumed to be enabled by this repository alone.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | EJS, HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Identity | IBM Cloud App ID |
| Authentication standards | OAuth 2.0, OpenID Connect, JWT |
| Tools | Git, GitHub, Visual Studio Code |

## Authentication Flow

1. A user opens the application and selects the sign-in option.
2. The application redirects the user to the IBM Cloud App ID authentication flow.
3. After successful authentication, the application receives the identity/token response used by its authentication integration.
4. Authenticated requests can access the protected note-management routes.
5. The user can create, view, edit, and delete their notes.
6. Signing out ends the authenticated session.

## Run Locally

### Prerequisites

- Node.js and npm
- A running MongoDB instance
- IBM Cloud App ID credentials/configuration for the authentication flow

### Setup

1. Clone this repository:

   ```bash
   git clone https://github.com/aryansharma-dev/IBM-Secure-NotePad-Web-Application..git
   cd IBM-Secure-NotePad-Web-Application.
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Make sure MongoDB is running. The original project setup uses:

   ```text
   mongodb://127.0.0.1:27017/todolist
   ```

   If your local configuration differs, update the database connection setting in the application accordingly.

4. Configure the IBM Cloud App ID values required by the project before testing sign-in.

5. Start the application:

   ```bash
   npm start
   ```

6. Open [http://localhost:5000](http://localhost:5000).

The app serves its EJS views from the `views` directory.

## Project Context

This repository contains the EJS-based version of Secure Notepad. A separate repository in this GitHub account contains another Secure Notepad project variant; the two should be treated as distinct implementations unless their code is intentionally consolidated.

## Future Improvements

- Add automated tests for authentication and note CRUD flows.
- Improve validation and error handling.
- Add note search and filtering.
- Consider autosave and note version history.
- Document deployment and environment configuration.

---

**Author:** Aryan Sharma  
**GitHub:** [aryansharma-dev](https://github.com/aryansharma-dev)
