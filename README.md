# Savage Auth

A full stack login and signup app. Make an account, log in, and land on a profile page that only exists if you are actually signed in. Log out and it is gone again, which is the whole point of auth.

**Live site:** https://savage-auth-ismail.onrender.com


## What it does

- Sign up with an email and password, log in, log out
- Passwords are hashed before they are stored, never saved in plain text
- Sessions keep you logged in between pages, and a protected profile page checks for a session before it renders
- Flash messages tell you plainly when a login fails instead of leaving you guessing

## Built with

- Node.js and Express
- MongoDB with Mongoose for the user accounts
- Passport with the local strategy for login, plus express-session for sessions
- EJS for the pages, bcrypt for password hashing

## How to run it

1. Clone the repo and check out the `answer` branch, that is where my code lives
2. Run `npm install`
3. Run `node server.js`
4. Open http://localhost:8080

The hardest part was the order of the middleware. Sessions have to exist before Passport can use them, and Passport has to run before any route can check whether somebody is logged in. Get that sequence wrong and every login looks successful while the profile page still bounces you out. Once the order clicked, the rest of the app behaved.

This app started from an auth tutorial structure, and it ended up teaching me enough that my later apps, Private Notes and Workout Log, both reuse the same login pattern.
