## Database Structure

Below is the structure of the main database for this application. Try deploying this application - a similar structure will be created when data is inputted, and it is viewable in the Firebase console.

```bash
database
├── contacts
│   └── <contact-id>
│       |── <field-1>: <value-1>
│       |── <field-2>: <value-2>
│       └── ...
|── locations
|   └── <location-id>
|       |── lastdownloaddate: <download-date>
|       |── name: <location-name>
|       └── numcontacts: <number-of-contacts>
└── users
    └── <user-id>
        |── email: <user-email>
        |── firstname: <user-first-name>
        |── lastname: <user-last-name>
        |── name: <user-full-name>
        |── notificationsettings
        |   └── emailapprove: <email to download csv data enabled or disabled [true or false]>
        └── signintype: <sign-in-type [email]>
```