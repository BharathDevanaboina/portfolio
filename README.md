# 🚀 Bharath Devanaboina - Portfolio Website

A modern, responsive portfolio website built with vanilla HTML, CSS, and JavaScript. Features a clean design with smooth animations, contact form integration, and easy content management.

![Portfolio Preview](https://img.shields.io/badge/Status-Live-success)
![HTML](https://img.shields.io/badge/HTML-5-orange)
![CSS](https://img.shields.io/badge/CSS-3-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow)

## ✨ Features

- **📱 Fully Responsive** - Works seamlessly on desktop, tablet, and mobile devices
- **🎨 Modern Design** - Clean bento-style layout with light, natural color palette
- **✨ Smooth Animations** - Scroll-reveal animations, floating background elements, and interactive hover effects
- **📬 Contact Form** - Integrated Web3Forms for easy submissions (no backend required)
- **🔄 Easy Updates** - All content managed through a single `data.js` file
- **⚡ Zero Build Tools** - No Node.js or npm required - just open `index.html`
- **🎯 SEO Optimized** - Proper meta tags and semantic HTML

## 🎯 Live Demo

🔗 [View Live Portfolio](https://bharathdevanaboina.github.io/portfolio)

## 📂 Project Structure

```
portfolio/
├── index.html          # Main HTML file with embedded CSS and JS
├── data.js             # All content (editable without touching code)
├── README.md           # This file
└── .gitignore          # Git ignore file
```

## 🚀 Quick Start

### 1. View Your Site
Once you deploy this (instructions below), your site will be live at:
`https://<your-username>.github.io/portfolio`

### 2. Update Content
You don't need to touch the code! Open `data.js` to change:
- Your Name & Title
- About Me text
- Experience & Skills
- Contact Info


**Example:**
```javascript
personal: {
    name: "Your Name",
    role: "Your Role",
    tagline: "Your tagline...",
    // ... more fields
}
```

### Setting Up Contact Form
1. Visit [Web3Forms](https://web3forms.com)
2. Sign up for a free account
3. Get your access key
4. In `index.html`, replace `YOUR_ACCESS_KEY_HERE` with your actual key:
   ```html
   <input type="hidden" name="access_key" value="your-actual-key">
   ```

### Customizing Colors
Edit CSS variables in `index.html`:
```css
:root {
    --bg-primary: #fdfbf7;      /* Background color */
    --accent: #6366f1;           /* Primary accent color */
    --text-primary: #1a1a1a;     /* Text color */
    /* ... more variables */
}
```

## 🛠️ Technologies Used

- **HTML5** - Structure and semantics
- **CSS3** - Styling with modern features (Grid, Flexbox, Animations)
- **JavaScript (ES6)** - Dynamic content rendering and interactions
- **Web3Forms** - Contact form submissions
- **Google Fonts** - Inter & Sora typography

## 📱 Responsive Design

The portfolio is fully responsive with breakpoints at:
- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: < 768px

## 🎨 Design Highlights

- **Floating Background Blobs** - Animated gradient shapes for depth
- **Scroll-Reveal Animations** - Elements fade in as you scroll
- **Staggered Card Entrance** - Cards appear with cascading delays
- **Glassmorphism Effects** - Subtle transparency and blur
- **Micro-interactions** - Hover effects, icon rotations, and smooth transitions

## 🌐 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contact

Bharath Devanaboina
- Email: bharath868695@gmail.com
- LinkedIn: [bharath-devanaboina](https://www.linkedin.com/in/bharath-devanaboina)
- Portfolio: [Live Site](https://bharathdevanaboina.github.io/portfolio)

## 🙏 Acknowledgments

- Icons: Emoji (native)
- Fonts: [Google Fonts](https://fonts.google.com)
- Form Service: [Web3Forms](https://web3forms.com)

---

⭐ If you found this helpful, please star the repository!
