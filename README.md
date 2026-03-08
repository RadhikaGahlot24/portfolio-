radhika gehlot - Personal Portfolio

A modern, responsive portfolio website with a stunning cyberpunk-inspired design featuring animated backgrounds, smooth transitions, and interactive elements.


## ✨ Features

- **🎨 Cyberpunk Theme** - Dark mode design with neon green and cyan accents
- **✍️ Typing Animation** - Dynamic text rotation showcasing multiple roles
- **🌟 Particle Background** - Animated canvas with connected particle effects
- **📊 Animated Skills** - Progress bars that animate on scroll
- **🎯 3D Card Effects** - Interactive project cards with tilt on hover
- **📱 Fully Responsive** - Optimized for mobile, tablet, and desktop
- **⚡ Smooth Animations** - Intersection Observer API for scroll-triggered animations
- **🎭 Glitch Effect** - Futuristic glitch animation on hero name
- **📧 Contact Form** - Working contact form with validation
- **🔗 Social Links** - Direct links to GitHub and LinkedIn profiles

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS Grid, Flexbox, and custom properties
- **JavaScript (Vanilla)** - No frameworks, pure JS for all interactions
- **Font Awesome** - Icons library
- **Google Fonts** - Orbitron & Rajdhani font families


## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Code editor (VS Code, Sublime Text, etc.) - optional for customization

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Madhav-Bharadwaj23/portfolio.git
   ```

2. **Navigate to project directory**
   ```bash
   cd portfolio
   ```

3. **Add your images**
   - Replace placeholder images with your own photos
   - Ensure image names match those in the HTML:
     - `radhika.jpeg` (Hero section)
     - `radhika.jpeg` (About section)
     - `project1.jpg`, `project2.jpg`, `project3.jpg`

4. **Open in browser**
   - Simply open `index.html` in your web browser
   - Or use a local server (recommended):
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve
   ```

5. **Visit** `http://localhost:8000` in your browser

## 🎨 Customization

### Change Colors

Edit the CSS variables in `style.css`:

```css
:root {
    --primary-color: #00ff88;      /* Main neon green */
    --secondary-color: #00d4ff;    /* Cyan accent */
    --accent-color: #ff0080;       /* Pink accent */
    --bg-dark: #0a0e27;            /* Dark background */
    --bg-darker: #050814;          /* Darker background */
}
```

### Update Content

1. **Personal Information** - Edit text in `index.html`
2. **Skills** - Modify skill percentages in the data-progress attributes
3. **Projects** - Update project cards with your own work
4. **Social Links** - Replace with your GitHub, LinkedIn, etc.

### Typing Animation

Change the rotating text in `script.js`:

```javascript
const textArray = ['Web Developer', 'BCA Student', 'Problem Solver', 'Tech Enthusiast', 'Creative Coder'];
```

## 📱 Responsive Breakpoints

- **Desktop**: 1024px and above
- **Tablet**: 768px - 1023px
- **Mobile**: Below 768px

## ⚡ Performance Optimizations

- CSS animations use GPU acceleration
- Intersection Observer for efficient scroll animations
- Optimized particle count for smooth 60fps animation
- Lazy loading implementation ready
- Minimal external dependencies

## 🎯 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ⚠️ IE11 (limited support)

## 📸 Screenshots

### Desktop View
![Desktop Preview](https://via.placeholder.com/800x400/0a0e27/00ff88?text=Add+Your+Screenshot)

### Mobile View
![Mobile Preview](https://via.placeholder.com/400x600/0a0e27/00ff88?text=Add+Your+Screenshot)

## 🔧 Future Enhancements

- [ ] Add dark/light theme toggle
- [ ] Integrate blog section
- [ ] Add more project showcases
- [ ] Implement backend for contact form
- [ ] Add testimonials section
- [ ] Include downloadable CV/Resume
- [ ] Add loading screen animation
- [ ] Integrate with CMS for easy updates

 Author
## 📄 Acknowledgments

- Design inspiration from modern cyberpunk aesthetics
- Icons by [Font Awesome](https://fontawesome.com)
- Fonts from [Google Fonts](https://fonts.google.com)
- Color palette inspired by coolor.co

---

<div align="center">
  <strong>Made with ❤️ and lots of ☕</strong>
  <br>
  <sub>Built by Madhav Bharadwaj</sub>
</div>
