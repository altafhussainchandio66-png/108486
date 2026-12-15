# Blueleaf Books — Online Book Store

A responsive five-page online bookstore student project built with HTML, CSS, JavaScript, Bootstrap 5, and Bootstrap Icons.

## Pages
- `index.html` — Home page and featured books
- `shop.html` — Book catalogue, search, category filter, and shopping cart
- `about.html` — About the bookstore
- `gallery.html` — Reading and bookstore image gallery
- `contact.html` — Contact details and contact form

## Run locally
1. Extract the ZIP file.
2. Open the `blueleaf-bookstore` folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.

No build command is needed. Bootstrap and Google Fonts load from CDNs, so an internet connection is needed for those assets.

## Features
- Responsive navigation and footer on all pages
- Shopping cart saved in browser `localStorage`
- Book search and category filtering
- Contact form validation; it prepares an email using the visitor's email application
- Demo checkout notice (no real payment processing)

## Deploy free on Vercel
1. Create a GitHub account and a Vercel account.
2. Create a new GitHub repository, for example `blueleaf-bookstore`.
3. Upload the complete contents of this folder to the repository (keep the `css` and `js` folders).
4. In the project folder, you can alternatively run:
   ```bash
   git init
   git add .
   git commit -m "Initial Blueleaf Books website"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/blueleaf-bookstore.git
   git push -u origin main
   ```
5. In Vercel, choose **Add New → Project**, import the GitHub repository.
6. For a plain HTML website, select **Other** as the framework preset if Vercel asks. Leave the build command empty and the output directory as `.` (the project root).
7. Click **Deploy**. Vercel will provide your live URL.

## Student project information
- Project: Blueleaf Books — Online Book Store
- Student: Altaf Hussain
- Registration No.: 2680104
- Phone: 03030083061
- Email: altafhussainchandio66@gmail.com

## Before submission
- Replace demo book prices and images if your instructor requires real inventory details.
- Test all five pages on mobile and desktop.
- The cart is a front-end demo; no real orders or payments are processed.
- The contact form opens the visitor's email application; it does not store messages on a server.
