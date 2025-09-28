# Task4-Mobile-App
# Task 4: Mobile-Friendly Website Using CSS Media Queries

## 🎯 Project Objective

The goal of this task was to convert an existing desktop-only website layout into a **mobile-friendly and responsive design** using modern CSS techniques, specifically **Media Queries**.

The primary target breakpoint for responsiveness was a screen width of **768px** and below, to ensure a smooth viewing experience on tablets and smartphones.

## 🛠️ Technologies Used

* **HTML5:** For the core structure and content.
* **CSS3:** For styling, including Flexbox for the initial desktop layout.
* **CSS Media Queries:** The core tool used to apply device-specific styles.

## ✨ Key Responsive Features Implemented

The following adjustments were made to ensure the layout is mobile-friendly, following the task's requirements:

1.  **Viewport Meta Tag:** Included in `index.html` to ensure proper scaling on all devices:
    ```html
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    ```
2.  **Layout Stacking:** The two-column desktop layout (main content and sidebar) was converted to a **single-column vertical stack** using `flex-direction: column` within the `@media (max-width: 768px)` query.
3.  **Navigation Adjustment:** The horizontal navigation menu was converted to a **vertical, full-width menu** where each link (`<a>`) is displayed as a block element.
4.  **Image Scaling:** All images are made fluid using `max-width: 100%` to ensure they scale down within their containers and prevent horizontal scrolling/overflow issues.
5.  **Font Sizes & Padding:** Reduced font sizes and adjusted padding/margins on smaller screens for a more compact and readable mobile experience.

## 🚀 How to View the Project

To see the responsive design in action:

1.  Clone this repository to your local machine:
    ```bash
    git clone [YOUR_REPOSITORY_URL]
    ```
2.  Open the `index.html` file in your web browser (e.g., Chrome, Firefox).
3.  **To test responsiveness:**
    * Open **Chrome DevTools** (F12 or right-click -> Inspect).
    * Click the **Toggle Device Toolbar** icon (or press `Ctrl + Shift + M`).
    * Change the viewport width to less than $768\text{px}$ to observe the layout transform from desktop to mobile.

---

