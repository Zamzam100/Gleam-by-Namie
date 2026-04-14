# ✦ Gleam by Namie — Website

A beautiful, fully functional jewelry showcase website for **Gleam by Namie**, a gold fashion jewelry business based in Nairobi, Kenya.

---

## 📁 Project Structure

Make sure all these files are in the **same folder**:

```
gleam-website/
├── gleam-by-namie.html                              ← The website
├── README.md                                        ← This file
├── WhatsApp_Image_2026-04-11_at_6_21_50_AM.jpeg    ← Classic Chunky Hoops
├── WhatsApp_Image_2026-04-11_at_6_21_50_AM__1_.jpeg ← Gold Star Drop Earrings
├── WhatsApp_Image_2026-04-11_at_6_21_51_AM.jpeg    ← Mirror Ball Studs
├── WhatsApp_Image_2026-04-11_at_6_21_51_AM__1_.jpeg ← Liquid Gold Discs
└── WhatsApp_Image_2026-04-11_at_6_21_40_AM.jpeg    ← Bow Luxe Studs
```

> ⚠️ If the images are not in the same folder as the HTML file, they will not display on the website.

---

## 🚀 How to Run Locally

### Option 1 — VS Code with Live Server (Recommended)

1. Install [VS Code](https://code.visualstudio.com/)
2. Install the **Live Server** extension by Ritwick Dey (from the Extensions sidebar)
3. Open your `gleam-website` folder in VS Code: **File → Open Folder**
4. Right-click `gleam-by-namie.html` → **Open with Live Server**
5. The site opens in your browser at `http://127.0.0.1:5500`

### Option 2 — Open Directly in Browser

1. Double-click `gleam-by-namie.html`
2. It opens in your default browser — no setup needed

---

## ✨ Website Features

| Feature | Details |
|---|---|
| Hero Section | Brand intro with tagline and featured product image |
| Product Gallery | Grid of all jewelry pieces with names, descriptions, and prices |
| Order via WhatsApp | Each product has an "Order" button that opens WhatsApp with a pre-filled message |
| Instagram & Email links | Direct links to `@gleamby.namie` and `kassimzamirah@gmail.com` |
| About Section | Brand story and values |
| Delivery Info | Explains the ordering and pickup process |
| Contact Section | WhatsApp, email, and Instagram links |
| Owner Admin Panel | Add or remove products without touching any code |
| Responsive Design | Works on mobile and desktop |

---

## 🔐 Owner Admin Panel

The admin panel lets you add new products to the website without editing any code.

### How to Access

1. Open the website
2. Click **"Owner Login"** in the top-right corner of the navigation bar
3. Enter the owner password

### Default Password

```
gleam2026
```

> ⚠️ Change this password after your first login (instructions below).

### How to Add a New Product

1. Log in to the Owner Panel
2. Fill in the **Product Name**, **Description**, and **Price**
3. Upload a photo from your computer
4. Click **Add Product**
5. The product appears instantly on the website

### How to Remove a Product

1. Log in to the Owner Panel
2. Scroll down to the **"Your added products"** list
3. Click **Remove** next to the product you want to delete

### How to Change Your Password

1. Log in to the Owner Panel
2. Scroll to the bottom of the panel
3. Enter your new password in both fields
4. Click **Update Password**

---

## 🌍 Going Live (Publishing Your Website)

To make your website accessible to anyone on the internet, you need to host it. Here are the easiest free options:

### Option 1 — Netlify (Easiest, Recommended)

1. Go to [netlify.com](https://netlify.com) and create a free account
2. Drag and drop your entire `gleam-website` folder onto the Netlify dashboard
3. Your site goes live instantly with a link like `gleam-by-namie.netlify.app`
4. You can set a custom domain (e.g. `gleambynamie.com`) later

### Option 2 — GitHub Pages

1. Create a free account at [github.com](https://github.com)
2. Create a new repository and upload your files
3. Go to **Settings → Pages** and enable GitHub Pages
4. Your site goes live at `yourusername.github.io/gleam-website`

---

## 📞 Business Contact Info

| Channel | Details |
|---|---|
| WhatsApp | +254 748 339 737 |
| Email | kassimzamirah@gmail.com |
| Instagram | [@gleamby.namie](https://instagram.com/gleamby.namie) |
| Pickup Location | CBD Dynamic Mall, Nairobi |

---

## 🛠️ Making Changes

### To update prices or descriptions
Open `gleam-by-namie.html` in VS Code and search (`Ctrl+F`) for the product name. Edit the price or description text directly.

### To add more products without the admin panel
Find the `DEFAULT_PRODUCTS` array near the bottom of the HTML file and add a new entry following the same format as the existing ones.

### To change brand colors
At the top of the HTML file, find the `:root { }` section. The main colors are:
- `--gold: #C9A84C` — the gold accent color
- `--cream: #FAF7F2` — the background color
- `--charcoal: #1A1A1A` — the dark color

---

