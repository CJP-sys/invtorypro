# InventoryPro

InventoryPro is a web-based inventory management project for organizing products and stock across warehouses. It brings common inventory workflows—products, suppliers, purchasing, sales, and reporting—into one browser interface.

**[Open the InventoryPro demo](https://inventory-00.web.app)** — the viewer experience uses sample data and is read-only.

The application is built with HTML, CSS, and vanilla JavaScript. Firebase Authentication provides sign-in, and Cloud Firestore stores administrator data. The project is hosted with Firebase Hosting.

> **Project status:** This is an early-stage student project. The deployed app includes a read-only viewer experience with sample data; administrator features require an authorized Firebase account and a configured Firebase project. Review the setup and security notes before using it with real business data.

## Features

- Product catalog with search, category and stock-status filters
- Multi-warehouse inventory views and stock tracking
- Supplier records and purchase-order workflows
- Sales-order workflows and customer records
- Dashboard summaries, charts, notifications, and audit records
- CSV product import and export
- Firebase Authentication with administrator access and a read-only viewer/demo mode
- Firestore rules that scope business data to the authorized administrator account

Feature availability depends on Firebase configuration and the account used to sign in. Viewer mode uses sample data and does not save changes.

## Technology

- HTML, CSS, and JavaScript modules
- Firebase Authentication
- Cloud Firestore
- Firebase Hosting
- Chart.js for dashboard visualizations

## Run locally

This is a static web application; no Java or MySQL installation is needed. Serve the repository's `public` directory over HTTP (ES modules do not work reliably when opening the page as a `file://` URL).

For example, with the Firebase CLI installed and authenticated:

```bash
firebase emulators:start --only hosting,auth,firestore
```

Or serve the `public` directory with any local static HTTP server. The app's Firebase configuration currently points to the project's configured Firebase services, so local hosting alone does not provide an isolated backend.

## Firebase setup and deployment

To run your own instance:

1. Create a Firebase project and register a web app.
2. Enable the sign-in providers used by the app in Firebase Authentication.
3. Create a Cloud Firestore database.
4. Update the Firebase configuration in `public/main/js/firebase.js` and `public/login.js` with your project's web app settings.
5. Review `firestore.rules` and update the administrator email used by the rules and `public/main/js/access.js` to the account you intend to authorize.
6. Add the local and deployed app URLs to the authorized domains in Firebase Authentication.
7. Install and sign in to the Firebase CLI, then deploy:

```bash
firebase deploy
```

The Hosting configuration serves files from `public`. The Firestore rules and indexes are configured in `firebase.json`.

## Security notes

Firebase web configuration is client-side configuration and is not a substitute for access control. Protect data with Firestore Security Rules, configure Authentication domains carefully, and review the included rules for your deployment. The current rules authorize business-data access using a specific administrator email; update that policy before deploying your own instance. Do not use the current deployment for sensitive production data without a security review.

## Roadmap

Planned improvements may include automated tests and CI, additional security and usability review, smoother setup for self-hosting, and expanded reporting and inventory workflows. These are goals for future development, not claims about completed features.

## Contributing

Issues and pull requests are welcome. For a proposed change, describe the problem it solves and include steps to reproduce or review it.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
