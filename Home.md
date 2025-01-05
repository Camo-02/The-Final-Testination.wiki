# The Final Testination

**"The Final Testination" is an open-source gamified web application created by [Unige](https://www.unige.it) students.**

---

## Table of Contents
- [Key Features](#key-features)
- [Set Up](#set-up)
- [Run Locally](#run-locally)
- [Stop Compose](#stop-compose)
- [Tests Locally](#tests-locally)
- [Download](#download)
- [Google Authentication](#google-authentication)
- [Emailware](#emailware)
- [Credits](#credits)
- [License](#license)

---

## Key Features

- **Login with Google**: Easily sign in using your Google account.
- **Email registration**: Register with a personal email address for access.
- **Level system**: 3 pre-existing levels with the option to add new ones.
- **Hints feature**: Get helpful hints to overcome challenges and progress.
- **User profile**: Track your completed levels and time spent.
- **Leaderboard**: Compare your performance with others on the leaderboard.

---
## Google authentication
To integrate Google authentication into your application, follow these steps:

### 1. Create OAuth Consent Screen
The OAuth consent screen is where users are prompted to grant access to their Google account information. This is where you define how your application will appear to users. You need to configure:

- **Application Name**
- **Authorized Domains**
- **Scopes** (permissions requested by the app)
- **Branding Information** (logo, application homepage)

### 2. Create Credentials
Once the OAuth consent screen is set up, you need to create credentials that will allow your app to authenticate users via Google:

- **Select OAuth 2.0 Client ID** as the credential type.
- Set the redirect URI for your application.
- Download the credentials file containing the client ID and client secret.

For further setup, visit the [Google Cloud Console](https://console.cloud.google.com).

### 3. Set Credentials in the frontend
Now you need to go to frontend/src/routes/login/+page.svelte and replace "Insert_Your_Client_ID" with the client id you obtained from the Google Console.

## Emailware 

## Credits

## License

MIT

---
