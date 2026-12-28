# Travell With Us 🌍✈️

A responsive travel and stay-booking landing page built with HTML, CSS, and JavaScript. This project showcases popular domestic and international travel destinations, trending Indian heritage sites, traveller stories, and a search interface for booking stays.

## ✨ Features

* **Responsive Navigation Bar:** Includes dropdown categories (`Hills`, `Beaches`, `Temples`, `Tombs`), links to listing/about pages, a registration button, and a mobile hamburger menu toggle.
* **Stay Search Bar:** Interactive form allowing users to input their destination, check-in/check-out dates, and guest count.
* **Exclusives Section:** Highlights top international and domestic destinations (London, Paris, India, Mexico, America) with starting prices.
* **Trending Places Carousel:** Showcases popular Indian destinations including Ayodhya, Agra, Jaipur, Rajgir, Bhabhua, and Rohtas.
* **Host Call-to-Action (CTA):** Dedicated banner encouraging users to earn money by sharing their extra space.
* **Travellers Stories:** Visual gallery highlighting travel experiences and popular tourism sites.
* **Smooth Scroll-to-Top Button:** Appears dynamically when scrolling down the page for easy navigation.

## 🛠️ Tech Stack

* **HTML5:** Semantic structure and layout.
* **CSS3:** Custom styling, responsive design, and animations (`style.css`).
* **JavaScript (Vanilla):** Mobile navigation toggle and smooth scroll-to-top functionality (`script.js` & inline script).
* **Font Awesome:** Icons for navigation, search, and social media links.

## 📂 Project Structure

```text
travell-with-us/
├── index.html          # Main landing page
├── listing.html        # Popular places listing page (linked)
├── about.html          # About Us page (linked)
├── style.css           # Stylesheet
├── script.js           # External JavaScript file
├── images/             # Image assets (logos, destination photos, stories)
└── README.md           # Project documentation
```

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Navigate to the project folder:**
   ```bash
   cd travell-with-us
   ```
3. **Open in browser:**
   Double-click `index.html` or run it using the **Live Server** extension in VS Code.

## 🔧 Quick Notes / Future Improvements

* **Code Fixes to Consider:**
  * In `index.html`, the menu icon calls `onclick="togglebtn()"`, while the script defines `toggleMenu()`. Aligning these names will ensure the mobile menu works smoothly.
  * The LinkedIn footer link currently points to `https://limkdin.com/` with class `fa-linkdin-in` (can be updated to `https://linkedin.com` and `fa-linkedin-in`).
  * Ensure `paris.jfif` and `london.jfif` match their respective headings (`London` and `Paris`) in the Exclusives section.
* **Planned Enhancements:**
  * Connect the search bar to a backend or filterable `listing.html` page.
  * Add date-picker functionality to the check-in and check-out inputs.

## 📄 License

Copyright © 2024 **Travell With Us**. All rights reserved.
