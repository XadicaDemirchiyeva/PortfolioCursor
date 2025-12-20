# Personal Portfolio Website

A modern, responsive personal portfolio website built with HTML, CSS, and JavaScript.

## 📁 Project Structure

```
portfolio/
│
├── index.html              # Main HTML file
│
├── css/                    # Stylesheets directory
│   ├── reset.css          # CSS reset/normalize
│   ├── variables.css      # CSS custom properties (design tokens)
│   ├── base.css           # Base element styles
│   ├── components.css     # Reusable UI components
│   ├── layout.css         # Layout and grid systems
│   └── responsive.css     # Media queries for responsive design
│
├── js/                     # JavaScript directory
│   └── main.js            # Main JavaScript file
│
├── assets/                 # Static assets directory
│   ├── images/            # Image files
│   ├── icons/             # Icon files
│   └── fonts/             # Custom fonts (if any)
│
└── README.md              # Project documentation
```

## 🏗️ Architecture Overview

### **Separation of Concerns**
- **HTML**: Structure and content
- **CSS**: Styling organized by purpose (reset, variables, base, components, layout, responsive)
- **JavaScript**: Interactivity and dynamic behavior

### **CSS Architecture (Modular Approach)**
1. **reset.css**: Normalizes browser defaults for consistent rendering
2. **variables.css**: Centralized design tokens (colors, typography, spacing) for easy theming
3. **base.css**: Global element styles (typography, headings, paragraphs)
4. **components.css**: Reusable UI components (buttons, cards, navigation, footer)
5. **layout.css**: Grid systems, flexbox utilities, spacing helpers
6. **responsive.css**: Media queries for mobile, tablet, and desktop breakpoints

### **JavaScript Structure**
- **main.js**: Entry point that initializes all functionality
- Modular functions for different features (navigation, scroll effects, animations)
- Event-driven architecture

## 🎨 Design System

The project uses CSS custom properties (variables) for:
- **Colors**: Primary, secondary, accent, text, and background colors
- **Typography**: Font families, sizes, and weights
- **Spacing**: Consistent spacing scale
- **Layout**: Max-width, border-radius, shadows, transitions

## 📱 Responsive Design

- **Desktop**: Full layout with multi-column grids
- **Tablet** (≤992px): Adjusted grid columns
- **Mobile** (≤768px): Single column layout
- **Small Mobile** (≤576px): Optimized typography and spacing

## 🚀 Getting Started

1. Open `index.html` in your browser
2. Start adding your content sections
3. Customize colors and styles in `css/variables.css`
4. Add your images to `assets/images/`

## 📝 Next Steps

Tell me which sections you'd like to include, and I'll help you build them out!

Common portfolio sections:
- Hero/Introduction
- About Me
- Skills
- Projects/Portfolio
- Experience
- Education
- Contact
- Testimonials

