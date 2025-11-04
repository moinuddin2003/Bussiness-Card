# 🌐 Instant Profile Card: HTML & CSS Showcase

This repository contains a clean, responsive digital business card/profile created entirely with **HTML and CSS**. It was developed as a practical project for the **Scrimba Frontend Development** curriculum to solidify foundational skills.

## 🚀 Live Project Link

The deployed version of this static profile card is available instantly:

**[instantprofile.netlify.app](https://instantprofile.netlify.app)**

---

## 🛠️ Technologies Used

This project strictly uses the core building blocks of the web:

* **HTML5:** For the semantic structure (card, image, text containers).
* **CSS3:** For all visual styling, layout, and interaction, including **Flexbox**, **CSS Variables**, and entry animations.

### Key CSS Features Implemented:

* **Color Palette:** Utilizes CSS Variables (`:root`) for easy theme customization.
* **Interactivity:** Smooth `transition` effects on element hover (for both the card and the avatar).
* **Animation:** A custom `@keyframes fadeInCard` provides a polished entry effect when the page loads.

---

## 📄 Code Guide for Reference

The following sections provide the source code snippets formatted with Markdown code fences for proper display on GitHub.

### `index.html` (Structure)

````html
<html>
    <head>
        <link rel="stylesheet" href="styles.css" />
    </head>
    <body>
        <div class="card">
            <img class="avatar" src="images/Moin.png">
            <div class="information">
                <h3>Muhammad Moinuddin</h3>
                <p>Frontend Developer</p>
                <h4>Karachi, Pakistan</h4>
            </div>
        </div>
    </body>
</html>
````
### `styles.css` (Styling)
````css
/* CSS HEX VARIABLES */
:root {
  --grape: #6f2dbdff;
  --amethyst: #a663ccff;
  --wisteria: #b298dcff;
  --columbia-blue: #b8d0ebff;
  --celeste: #b9faf8ff;
}

/*  Body Styles */
body {
  margin: 20px;
  font-family: "Verdana", Geneva, Tahoma, sans-serif;
  background: linear-gradient(135deg, var(--celeste), var(--columbia-blue));
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

/* 🖼 Avatar */
.avatar {
  width: 150px;
  height: 200px;
  object-fit: cover;
  border-radius: 15px;
  border: 3px solid var(--amethyst);
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.2);
  transition: transform 0.4s ease, box-shadow 0.4s ease;
}
.information {
  text-align: center;
}

.avatar:hover {
  transform: scale(1.05) rotate(2deg);
  box-shadow: 0 10px 18px rgba(0, 0, 0, 0.25);
}

.card {
  width: 420px;
  padding: 25px;
  background: var(--columbia-blue);
  color: var(--grape);
  border-radius: 20px;
  border: 4px solid var(--wisteria);
  display: flex;
  align-items: center;
  gap: 20px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
  transition: transform 0.4s ease, box-shadow 0.4s ease, border-color 0.4s ease;
}

/*  Hover + Animation */
.card:hover {
  transform: translateY(-8px) scale(1.03);
  box-shadow: 0 16px 30px rgba(0, 0, 0, 0.25);
  border-color: var(--amethyst);
}

/*  Entry Animation */
@keyframes fadeInCard {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.card {
  animation: cubic-bezier(0.455, 0.03, 0.515, 0.955) fadeInCard 0.8s forwards;
}
````
