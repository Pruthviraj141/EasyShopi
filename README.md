# EasyShopi

A mobile-friendly online storefront for a local fashion seller, featuring sarees, dresses, jewellery and more. Customers browse the product catalogue, build a cart and send order enquiries through WhatsApp.

[View the storefront](https://easyshopi.web.app/)

## Features

- Responsive catalogue with category filters and product images
- Cart saved in the browser and WhatsApp-based ordering
- Admin login and dashboard for adding, editing and removing products
- Product data in Firebase Firestore and image uploads through Cloudinary

## Run locally

```bash
npm install
npm start
```

Configure a Firebase project in `src/firebase.js` and your Cloudinary settings in `src/AdminPanel.js` if running your own instance.

**Stack:** React, Tailwind CSS, Framer Motion, Firebase Authentication, Firestore, Cloudinary, Firebase Hosting.
