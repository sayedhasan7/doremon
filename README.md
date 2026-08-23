# 🎨 Doraemon CSS Art

A pure **HTML & CSS recreation of Doraemon**, created entirely with CSS shapes and HTML elements — without using images, SVGs, Canvas, JavaScript, or external UI libraries.

🔗 **Live Demo:**
https://doremon-bay.vercel.app/

📦 **Repository:**
https://github.com/sayedhasan7/doremon

---

## 🐱 About the Project

This project is a frontend experiment focused on creating a recognizable **Doraemon character using only HTML and CSS**.

Instead of using an image or SVG, the character is constructed from individual HTML elements and styled with CSS to create:

* 👀 Eyes
* 🔵 Face
* 🔴 Nose
* 👄 Mouth
* 🔔 Bell
* 🔵 Body
* 👜 Pocket
* 🤲 Hands
* 🦵 Legs
* 🎨 Character details and proportions

The project demonstrates how complex illustrations can be built using basic HTML elements and CSS positioning, borders, pseudo-elements, shapes, and styling techniques.

---

## ✨ Features

* 🎨 Pure CSS illustration
* 🚫 No external images
* 🚫 No SVG
* 🚫 No Canvas
* 🚫 No JavaScript
* ⚡ Lightweight implementation
* 📱 Responsive layout
* 🧩 Built using individual HTML elements
* 🎯 CSS-based character construction
* 🌐 Deployed on Vercel

---

## 🛠️ Technologies Used

| Technology | Purpose             |
| ---------- | ------------------- |
| HTML5      | Character structure |
| CSS3       | Drawing and styling |
| Vercel     | Deployment          |
| Git        | Version control     |
| GitHub     | Source code hosting |

---

## 📂 Project Structure

```text
doremon/
│
├── index.html
├── index.css
├── .gitignore
└── README.md
```

The repository intentionally keeps the implementation simple, with the character structure defined in `index.html` and the visual styling handled through `index.css`.

---

## 🧩 How It Works

The Doraemon illustration is built by combining multiple HTML elements.

For example, the face contains separate elements for the eyes, pupils, nose, mouth, facial lines, and other details.

```html
<div class="eye-container">
    <div class="eye1">
        <div class="black-eye1">
            <div class="white-eye"></div>
        </div>
    </div>

    <div class="eye2">
        <div class="black-eye2">
            <div class="white-eye"></div>
        </div>
    </div>
</div>
```

These elements are then transformed into the required shapes using CSS.

The same approach is used for the body, hands, legs, pocket, collar and bell.

---

## 🎨 CSS Illustration Technique

The project uses CSS properties such as:

* `border-radius`
* `border`
* `position`
* `absolute`
* `relative`
* `width`
* `height`
* `transform`
* `overflow`
* `background`
* CSS pseudo-elements

These properties are combined to create the different geometric parts of the character.

For example:

```css
.eye1 {
    width: 50px;
    height: 70px;
    border-radius: 50%;
}
```

By combining simple shapes and positioning them correctly, a complete character illustration can be created without any image assets.

---

## 🚀 Run Locally

Since this is a static HTML/CSS project, there are no dependencies or build tools required.

### 1. Clone the repository

```bash
git clone https://github.com/sayedhasan7/doremon.git
```

### 2. Enter the project directory

```bash
cd doremon
```

### 3. Open the project

Simply open:

```text
index.html
```

in your browser.

You can also use **VS Code Live Server** for a better development experience.

---

## 🌐 Live Demo

The project is deployed and available online:

### 👉 https://doremon-bay.vercel.app/

---

## 📸 Preview

Add a screenshot/GIF of the project here:

```md
![Doraemon CSS Art Preview](./preview.png)
```

> Recommended: add a `preview.png` screenshot to the repository and uncomment/use the image above.

---

## 💡 What I Learned

This project was created to practice and demonstrate:

* Advanced CSS positioning
* Creating custom shapes with CSS
* Working with nested HTML elements
* CSS-based illustration techniques
* Responsive layout techniques
* Breaking a complex visual into smaller components
* Pixel-level positioning and styling
* Building UI without relying on external assets

---

## 🔮 Future Improvements

Possible improvements for future versions:

* [ ] Add CSS animations
* [ ] Add blinking eyes
* [ ] Add bell animation
* [ ] Add hover interactions
* [ ] Improve responsive scaling
* [ ] Add a background scene
* [ ] Create other Doraemon characters using CSS
* [ ] Add a CSS-only animation showcase
* [ ] Improve accessibility and semantic HTML

---

## 🤝 Contributing

Contributions, ideas, and improvements are welcome.

### Fork the repository

```bash
git fork https://github.com/sayedhasan7/doremon
```

Or fork it directly from GitHub.

### Create a branch

```bash
git checkout -b feature/your-feature
```

### Commit your changes

```bash
git add .
git commit -m "feat: improve Doraemon illustration"
```

### Push your branch

```bash
git push origin feature/your-feature
```

Then open a Pull Request.

---

## 📄 License

This project is created for **educational and frontend practice purposes**.

Doraemon and related characters are properties of their respective copyright holders.

---

## 👨‍💻 Author

### Sayed Hasan Mehdi

Frontend / Full Stack Developer

GitHub:
https://github.com/sayedhasan7

---

## ⭐ Support

If you like this project, consider giving the repository a ⭐ on GitHub.

It helps support the project and encourages more CSS experiments.

---

<div align="center">

### 🐱 Built with HTML & CSS

**No images. No SVG. Just CSS.**

⭐ Star the repository if you like it!

</div>
