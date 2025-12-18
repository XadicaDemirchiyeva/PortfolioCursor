# Personal portfolio website structure
_Exported on 12/18/2025 at 16:22:08 GMT+4 from Cursor (2.2.36)_

---

**User**

I want to create a personal portfolio website. On this portfolio website, mainly HTML, CSS, and JavaScript will be used. I will explain step by step which sections it will include. First, how should the structure be and how should I build the architecture?

---

**Cursor**

Setting up a clean, scalable structure for the portfolio. Creating the initial architecture:


Creating a clean, scalable portfolio structure:


```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Personal Portfolio Website">
    <title>Your Name - Portfolio</title>
    
    <!-- CSS Files -->
    <link rel="stylesheet" href="css/reset.css">
    <link rel="stylesheet" href="css/variables.css">
    <link rel="stylesheet" href="css/base.css">
    <link rel="stylesheet" href="css/components.css">
    <link rel="stylesheet" href="css/layout.css">
    <link rel="stylesheet" href="css/responsive.css">
</head>
<body>
    <!-- Navigation -->
    <nav class="navbar" id="navbar">
        <!-- Navigation content will be added here -->
    </nav>

    <!-- Main Content -->
    <main>
        <!-- Sections will be added here -->
    </main>

    <!-- Footer -->
    <footer class="footer" id="footer">
        <!-- Footer content will be added here -->
    </footer>

    <!-- JavaScript Files -->
    <script src="js/main.js"></script>
</body>
</html>

```

```css
/* CSS Reset - Normalize browser defaults */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
    line-height: 1.6;
    color: #333;
}

ul {
    list-style: none;
}

a {
    text-decoration: none;
    color: inherit;
}

img {
    max-width: 100%;
    height: auto;
    display: block;
}

button {
    border: none;
    background: none;
    cursor: pointer;
    font-family: inherit;
}

```

```css
/* CSS Variables - Design tokens for consistent theming */
:root {
    /* Colors */
    --primary-color: #007bff;
    --secondary-color: #6c757d;
    --accent-color: #ff6b6b;
    --text-primary: #212529;
    --text-secondary: #6c757d;
    --bg-primary: #ffffff;
    --bg-secondary: #f8f9fa;
    --bg-dark: #212529;
    
    /* Typography */
    --font-primary: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
    --font-heading: 'Arial', sans-serif;
    --font-size-base: 16px;
    --font-size-sm: 14px;
    --font-size-lg: 18px;
    --font-size-xl: 24px;
    --font-size-2xl: 32px;
    --font-size-3xl: 48px;
    
    /* Spacing */
    --spacing-xs: 0.5rem;
    --spacing-sm: 1rem;
    --spacing-md: 1.5rem;
    --spacing-lg: 2rem;
    --spacing-xl: 3rem;
    --spacing-2xl: 4rem;
    
    /* Layout */
    --max-width: 1200px;
    --border-radius: 8px;
    --box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
    --transition: all 0.3s ease;
    
    /* Breakpoints (for reference in media queries) */
    --breakpoint-sm: 576px;
    --breakpoint-md: 768px;
    --breakpoint-lg: 992px;
    --breakpoint-xl: 1200px;
}

```

```css
/* Base Styles - Global element styles */
body {
    font-size: var(--font-size-base);
    color: var(--text-primary);
    background-color: var(--bg-primary);
}

h1, h2, h3, h4, h5, h6 {
    font-family: var(--font-heading);
    font-weight: 700;
    line-height: 1.2;
    margin-bottom: var(--spacing-md);
}

h1 {
    font-size: var(--font-size-3xl);
}

h2 {
    font-size: var(--font-size-2xl);
}

h3 {
    font-size: var(--font-size-xl);
}

p {
    margin-bottom: var(--spacing-sm);
}

section {
    padding: var(--spacing-2xl) 0;
}

.container {
    max-width: var(--max-width);
    margin: 0 auto;
    padding: 0 var(--spacing-md);
}

.section-title {
    text-align: center;
    margin-bottom: var(--spacing-xl);
    position: relative;
}

.section-title::after {
    content: '';
    display: block;
    width: 60px;
    height: 4px;
    background: var(--primary-color);
    margin: var(--spacing-sm) auto 0;
    border-radius: 2px;
}

```

```css
/* Component Styles - Reusable UI components */

/* Buttons */
.btn {
    display: inline-block;
    padding: var(--spacing-sm) var(--spacing-lg);
    border-radius: var(--border-radius);
    font-weight: 600;
    transition: var(--transition);
    text-align: center;
}

.btn-primary {
    background-color: var(--primary-color);
    color: white;
}

.btn-primary:hover {
    background-color: #0056b3;
    transform: translateY(-2px);
    box-shadow: var(--box-shadow);
}

.btn-secondary {
    background-color: var(--secondary-color);
    color: white;
}

.btn-outline {
    border: 2px solid var(--primary-color);
    color: var(--primary-color);
    background: transparent;
}

.btn-outline:hover {
    background-color: var(--primary-color);
    color: white;
}

/* Cards */
.card {
    background: var(--bg-primary);
    border-radius: var(--border-radius);
    box-shadow: var(--box-shadow);
    padding: var(--spacing-lg);
    transition: var(--transition);
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

/* Navigation */
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: var(--bg-primary);
    box-shadow: var(--box-shadow);
    z-index: 1000;
    transition: var(--transition);
}

.navbar.scrolled {
    box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
}

/* Footer */
.footer {
    background-color: var(--bg-dark);
    color: white;
    padding: var(--spacing-xl) 0;
    text-align: center;
}

```

```css
/* Layout Styles - Page structure and grid systems */

/* Grid System */
.grid {
    display: grid;
    gap: var(--spacing-lg);
}

.grid-2 {
    grid-template-columns: repeat(2, 1fr);
}

.grid-3 {
    grid-template-columns: repeat(3, 1fr);
}

.grid-4 {
    grid-template-columns: repeat(4, 1fr);
}

/* Flexbox Utilities */
.flex {
    display: flex;
}

.flex-center {
    display: flex;
    justify-content: center;
    align-items: center;
}

.flex-between {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.flex-column {
    flex-direction: column;
}

/* Spacing Utilities */
.mt-sm { margin-top: var(--spacing-sm); }
.mt-md { margin-top: var(--spacing-md); }
.mt-lg { margin-top: var(--spacing-lg); }
.mb-sm { margin-bottom: var(--spacing-sm); }
.mb-md { margin-bottom: var(--spacing-md); }
.mb-lg { margin-bottom: var(--spacing-lg); }

/* Text Utilities */
.text-center { text-align: center; }
.text-left { text-align: left; }
.text-right { text-align: right; }

```

```css
/* Responsive Styles - Media queries for different screen sizes */

/* Tablet */
@media (max-width: 992px) {
    .grid-3 {
        grid-template-columns: repeat(2, 1fr);
    }
    
    .grid-4 {
        grid-template-columns: repeat(2, 1fr);
    }
    
    h1 {
        font-size: var(--font-size-2xl);
    }
    
    h2 {
        font-size: var(--font-size-xl);
    }
}

/* Mobile */
@media (max-width: 768px) {
    .grid-2,
    .grid-3,
    .grid-4 {
        grid-template-columns: 1fr;
    }
    
    section {
        padding: var(--spacing-xl) 0;
    }
    
    .container {
        padding: 0 var(--spacing-sm);
    }
    
    h1 {
        font-size: var(--font-size-xl);
    }
    
    h2 {
        font-size: var(--font-size-lg);
    }
}

/* Small Mobile */
@media (max-width: 576px) {
    :root {
        --font-size-3xl: 36px;
        --font-size-2xl: 28px;
    }
}

```

```javascript
// Main JavaScript file - Entry point for all functionality

// Wait for DOM to be fully loaded
document.addEventListener('DOMContentLoaded', function() {
    // Initialize all functionality
    initNavigation();
    initScrollEffects();
    initAnimations();
});

// Navigation functionality
function initNavigation() {
    const navbar = document.getElementById('navbar');
    
    // Add scroll effect to navbar
    window.addEventListener('scroll', function() {
        if (window.scrollY > 50) {
            navbar.classList.add('scrolled');
        } else {
            navbar.classList.remove('scrolled');
        }
    });
    
    // Smooth scroll for anchor links
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function(e) {
            e.preventDefault();
            const target = document.querySelector(this.getAttribute('href'));
            if (target) {
                target.scrollIntoView({
                    behavior: 'smooth',
                    block: 'start'
                });
            }
        });
    });
}

// Scroll effects
function initScrollEffects() {
    // Add scroll reveal animations
    const observerOptions = {
        threshold: 0.1,
        rootMargin: '0px 0px -50px 0px'
    };
    
    const observer = new IntersectionObserver(function(entries) {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                entry.target.classList.add('visible');
            }
        });
    }, observerOptions);
    
    // Observe elements with fade-in class
    document.querySelectorAll('.fade-in').forEach(el => {
        observer.observe(el);
    });
}

// Animation initialization
function initAnimations() {
    // Add any additional animations here
    console.log('Portfolio website initialized');
}

```

```markdown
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

```

Creating the asset directories:


Creating the directories in the workspace:


Created the portfolio structure. Summary:

## Portfolio website architecture

### File structure
```
portfolio/
├── index.html              # Main HTML file
├── css/                    # Organized stylesheets
│   ├── reset.css          # Browser normalization
│   ├── variables.css      # Design tokens (colors, fonts, spacing)
│   ├── base.css           # Global element styles
│   ├── components.css     # Reusable components (buttons, cards)
│   ├── layout.css         # Grid & flexbox utilities
│   └── responsive.css     # Mobile/tablet breakpoints
├── js/
│   └── main.js            # Main JavaScript functionality
├── assets/                 # Static files
│   ├── images/
│   ├── icons/
│   └── fonts/
└── README.md              # Documentation
```

### Architecture principles

1. Modular CSS: Styles split by purpose for easier maintenance
2. CSS variables: Centralized design tokens in `variables.css` for quick theming
3. Mobile-first: Responsive breakpoints for all screen sizes
4. Component-based: Reusable UI components (buttons, cards, navigation)
5. Clean JavaScript: Organized, event-driven code

### Features included

- Smooth scrolling navigation
- Scroll-triggered navbar effects
- Responsive grid system
- Reusable button styles
- Card components with hover effects
- Utility classes for spacing and layout

### Next steps

Share the sections you want, and I’ll build them. Common sections:
- Hero/Introduction
- About Me
- Skills/Technologies
- Projects/Portfolio
- Experience
- Education
- Contact Form
- Testimonials

Which sections should we add?

```plaintext
portfolio/
├── index.html              # Main HTML file
├── css/                    # Organized stylesheets
│   ├── reset.css          # Browser normalization
│   ├── variables.css      # Design tokens (colors, fonts, spacing)
│   ├── base.css           # Global element styles
│   ├── components.css     # Reusable components (buttons, cards)
│   ├── layout.css         # Grid & flexbox utilities
│   └── responsive.css     # Mobile/tablet breakpoints
├── js/
│   └── main.js            # Main JavaScript functionality
├── assets/                 # Static files
│   ├── images/
│   ├── icons/
│   └── fonts/
└── README.md              # Documentation
```

```plaintext
portfolio/
├── index.html              # Main HTML file
├── css/                    # Organized stylesheets
│   ├── reset.css          # Browser normalization
│   ├── variables.css      # Design tokens (colors, fonts, spacing)
│   ├── base.css           # Global element styles
│   ├── components.css     # Reusable components (buttons, cards)
│   ├── layout.css         # Grid & flexbox utilities
│   └── responsive.css     # Mobile/tablet breakpoints
├── js/
│   └── main.js            # Main JavaScript functionality
├── assets/                 # Static files
│   ├── images/
│   ├── icons/
│   └── fonts/
└── README.md              # Documentation
```

---

**User**

i need this requirment 
Your website should have the following pages: - Home Page with a profi le photo and a text summarizing who you are, etc. - About Page introducing your background, qualifi cations, conducted activities, (not necessarily only in this course), etc. - Projects Page introducing your projects (each should have title, description, photos/screenshots, etc.). It must include Project 1, and, optionally, Project 2 (Hour of Code). Any other project that you wish to add can also be added. - Any other page that you would like to add (e.g. resume, blog, etc). Additionally, make sure to have: - Navigation bar (menu) and Footer. - Icons leading to your Github and Codecademy profi les (you can also add additional links). - In the website, you should also have a link to the Github repository of the website. Your repository should be public. - Responsive design which will adapt your website for phones and tablets. - Modularized and clean code/repository structure.

---

**Cursor**

Building the portfolio with the required pages and features. Creating the sections step by step.


Building the portfolio with all required sections:


```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Personal Portfolio Website">
    <title>Your Name - Portfolio</title>
    
    <!-- CSS Files -->
    <link rel="stylesheet" href="css/reset.css">
    <link rel="stylesheet" href="css/variables.css">
    <link rel="stylesheet" href="css/base.css">
    <link rel="stylesheet" href="css/components.css">
    <link rel="stylesheet" href="css/layout.css">
    <link rel="stylesheet" href="css/responsive.css">
    
    <!-- Font Awesome for icons (or you can use your own icon set) -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
    <!-- Navigation -->
    <nav class="navbar" id="navbar">
        <div class="container">
            <div class="nav-wrapper">
                <a href="#home" class="logo">Portfolio</a>
                <button class="mobile-menu-toggle" id="mobileMenuToggle" aria-label="Toggle menu">
                    <span></span>
                    <span></span>
                    <span></span>
                </button>
                <ul class="nav-menu" id="navMenu">
                    <li><a href="#home" class="nav-link">Home</a></li>
                    <li><a href="#about" class="nav-link">About</a></li>
                    <li><a href="#projects" class="nav-link">Projects</a></li>
                    <li><a href="#resume" class="nav-link">Resume</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Main Content -->
    <main>
        <!-- Home Section -->
        <section id="home" class="hero-section">
            <div class="container">
                <div class="hero-content fade-in">
                    <div class="profile-image-wrapper">
                        <img src="assets/images/profile-photo.jpg" alt="Profile Photo" class="profile-photo" id="profilePhoto">
                        <div class="profile-placeholder" id="profilePlaceholder">
                            <i class="fas fa-user"></i>
                        </div>
                    </div>
                    <div class="hero-text">
                        <h1>Your Name</h1>
                        <p class="hero-subtitle">Web Developer | Programmer | Creative Thinker</p>
                        <p class="hero-description">
                            Welcome to my portfolio! I'm a passionate developer with a love for creating 
                            innovative web solutions. This website showcases my journey, projects, and 
                            the skills I've developed along the way. Explore my work and feel free to 
                            reach out if you'd like to collaborate!
                        </p>
                        <div class="hero-buttons">
                            <a href="#projects" class="btn btn-primary">View Projects</a>
                            <a href="#about" class="btn btn-outline">Learn More</a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- About Section -->
        <section id="about" class="about-section">
            <div class="container">
                <h2 class="section-title fade-in">About Me</h2>
                <div class="about-content fade-in">
                    <div class="about-text">
                        <h3>Background</h3>
                        <p>
                            I'm a dedicated developer with a strong foundation in web technologies. 
                            My journey in programming started with a curiosity about how websites work, 
                            and it has evolved into a passion for creating user-friendly, responsive, 
                            and efficient web applications.
                        </p>
                        
                        <h3>Qualifications</h3>
                        <ul class="qualifications-list">
                            <li><i class="fas fa-check-circle"></i> Bachelor's Degree in Computer Science (or relevant field)</li>
                            <li><i class="fas fa-check-circle"></i> Web Development Certification</li>
                            <li><i class="fas fa-check-circle"></i> Proficient in HTML, CSS, JavaScript</li>
                            <li><i class="fas fa-check-circle"></i> Experience with modern frameworks and tools</li>
                        </ul>
                        
                        <h3>Activities & Interests</h3>
                        <p>
                            Beyond coding, I'm actively involved in various activities that enhance my skills:
                        </p>
                        <ul class="activities-list">
                            <li><i class="fas fa-code"></i> Participating in coding challenges and hackathons</li>
                            <li><i class="fas fa-users"></i> Contributing to open-source projects</li>
                            <li><i class="fas fa-book"></i> Continuous learning through online courses and tutorials</li>
                            <li><i class="fas fa-laptop-code"></i> Building personal projects to explore new technologies</li>
                            <li><i class="fas fa-graduation-cap"></i> Teaching and mentoring others in programming</li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- Projects Section -->
        <section id="projects" class="projects-section">
            <div class="container">
                <h2 class="section-title fade-in">My Projects</h2>
                <div class="projects-grid">
                    <!-- Project 1 -->
                    <article class="project-card card fade-in">
                        <div class="project-image-wrapper">
                            <img src="assets/images/project1-screenshot.jpg" alt="Project 1 Screenshot" class="project-image" id="project1Image">
                            <div class="project-placeholder" id="project1Placeholder">
                                <i class="fas fa-image"></i>
                            </div>
                        </div>
                        <div class="project-content">
                            <h3>Project 1</h3>
                            <p class="project-description">
                                This is my first major project. It demonstrates my skills in web development 
                                and showcases a complete application with modern design principles. The project 
                                includes responsive design, interactive features, and clean code architecture.
                            </p>
                            <div class="project-tech">
                                <span class="tech-tag">HTML</span>
                                <span class="tech-tag">CSS</span>
                                <span class="tech-tag">JavaScript</span>
                            </div>
                            <div class="project-links">
                                <a href="#" class="btn btn-primary" target="_blank" rel="noopener noreferrer">
                                    <i class="fas fa-external-link-alt"></i> Live Demo
                                </a>
                                <a href="#" class="btn btn-outline" target="_blank" rel="noopener noreferrer">
                                    <i class="fab fa-github"></i> View Code
                                </a>
                            </div>
                        </div>
                    </article>

                    <!-- Project 2 - Hour of Code -->
                    <article class="project-card card fade-in">
                        <div class="project-image-wrapper">
                            <img src="assets/images/project2-hour-of-code.jpg" alt="Hour of Code Project Screenshot" class="project-image" id="project2Image">
                            <div class="project-placeholder" id="project2Placeholder">
                                <i class="fas fa-image"></i>
                            </div>
                        </div>
                        <div class="project-content">
                            <h3>Hour of Code Project</h3>
                            <p class="project-description">
                                This project was created as part of the Hour of Code initiative. It's an 
                                educational web application designed to teach programming concepts in an 
                                interactive and engaging way. The project features gamified learning 
                                elements and step-by-step tutorials.
                            </p>
                            <div class="project-tech">
                                <span class="tech-tag">HTML</span>
                                <span class="tech-tag">CSS</span>
                                <span class="tech-tag">JavaScript</span>
                            </div>
                            <div class="project-links">
                                <a href="#" class="btn btn-primary" target="_blank" rel="noopener noreferrer">
                                    <i class="fas fa-external-link-alt"></i> Live Demo
                                </a>
                                <a href="#" class="btn btn-outline" target="_blank" rel="noopener noreferrer">
                                    <i class="fab fa-github"></i> View Code
                                </a>
                            </div>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- Resume Section -->
        <section id="resume" class="resume-section">
            <div class="container">
                <h2 class="section-title fade-in">Resume</h2>
                <div class="resume-content fade-in">
                    <div class="resume-card card">
                        <h3>Download My Resume</h3>
                        <p>Get a detailed overview of my experience, skills, and qualifications.</p>
                        <a href="assets/resume.pdf" class="btn btn-primary" download>
                            <i class="fas fa-download"></i> Download PDF
                        </a>
                    </div>
                    
                    <div class="resume-preview">
                        <h3>Quick Overview</h3>
                        <div class="resume-details">
                            <div class="resume-item">
                                <h4><i class="fas fa-briefcase"></i> Experience</h4>
                                <ul>
                                    <li>Web Developer - Company Name (2022 - Present)</li>
                                    <li>Junior Developer - Previous Company (2020 - 2022)</li>
                                </ul>
                            </div>
                            <div class="resume-item">
                                <h4><i class="fas fa-graduation-cap"></i> Education</h4>
                                <ul>
                                    <li>Bachelor's in Computer Science - University Name (2016 - 2020)</li>
                                    <li>Web Development Bootcamp - Institution Name (2020)</li>
                                </ul>
                            </div>
                            <div class="resume-item">
                                <h4><i class="fas fa-tools"></i> Skills</h4>
                                <div class="skills-grid">
                                    <span class="skill-item">HTML5</span>
                                    <span class="skill-item">CSS3</span>
                                    <span class="skill-item">JavaScript</span>
                                    <span class="skill-item">React</span>
                                    <span class="skill-item">Node.js</span>
                                    <span class="skill-item">Git</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="footer" id="footer">
        <div class="container">
            <div class="footer-content">
                <div class="footer-text">
                    <p>&copy; 2024 Your Name. All rights reserved.</p>
                    <p class="footer-note">Built with HTML, CSS, and JavaScript</p>
                </div>
                <div class="social-links">
                    <a href="https://github.com/yourusername" target="_blank" rel="noopener noreferrer" 
                       class="social-link" aria-label="GitHub Profile">
                        <i class="fab fa-github"></i>
                    </a>
                    <a href="https://www.codecademy.com/profiles/yourusername" target="_blank" rel="noopener noreferrer" 
                       class="social-link" aria-label="Codecademy Profile">
                        <i class="fas fa-code"></i>
                    </a>
                    <a href="https://linkedin.com/in/yourusername" target="_blank" rel="noopener noreferrer" 
                       class="social-link" aria-label="LinkedIn Profile">
                        <i class="fab fa-linkedin"></i>
                    </a>
                </div>
                <div class="repository-link">
                    <a href="https://github.com/yourusername/portfolio-website" target="_blank" rel="noopener noreferrer" 
                       class="repo-link">
                        <i class="fab fa-github"></i> View Source Code on GitHub
                    </a>
                </div>
            </div>
        </div>
    </footer>

    <!-- JavaScript Files -->
    <script src="js/main.js"></script>
</body>
</html>


```

Enhancing CSS for all sections and adding mobile menu styles:


```css
/* Component Styles - Reusable UI components */

/* Buttons */
.btn {
    display: inline-block;
    padding: var(--spacing-sm) var(--spacing-lg);
    border-radius: var(--border-radius);
    font-weight: 600;
    transition: var(--transition);
    text-align: center;
    cursor: pointer;
}

.btn-primary {
    background-color: var(--primary-color);
    color: white;
}

.btn-primary:hover {
    background-color: #0056b3;
    transform: translateY(-2px);
    box-shadow: var(--box-shadow);
}

.btn-secondary {
    background-color: var(--secondary-color);
    color: white;
}

.btn-outline {
    border: 2px solid var(--primary-color);
    color: var(--primary-color);
    background: transparent;
}

.btn-outline:hover {
    background-color: var(--primary-color);
    color: white;
}

/* Cards */
.card {
    background: var(--bg-primary);
    border-radius: var(--border-radius);
    box-shadow: var(--box-shadow);
    padding: var(--spacing-lg);
    transition: var(--transition);
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

/* Navigation */
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: var(--bg-primary);
    box-shadow: var(--box-shadow);
    z-index: 1000;
    transition: var(--transition);
    padding: var(--spacing-sm) 0;
}

.navbar.scrolled {
    box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
    padding: var(--spacing-xs) 0;
}

.nav-wrapper {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: var(--font-size-xl);
    font-weight: 700;
    color: var(--primary-color);
}

.nav-menu {
    display: flex;
    gap: var(--spacing-lg);
    align-items: center;
}

.nav-link {
    color: var(--text-primary);
    font-weight: 500;
    transition: var(--transition);
    position: relative;
    padding: var(--spacing-xs) 0;
}

.nav-link:hover {
    color: var(--primary-color);
}

.nav-link::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 2px;
    background: var(--primary-color);
    transition: var(--transition);
}

.nav-link:hover::after {
    width: 100%;
}

.mobile-menu-toggle {
    display: none;
    flex-direction: column;
    gap: 4px;
    background: none;
    border: none;
    cursor: pointer;
    padding: var(--spacing-xs);
}

.mobile-menu-toggle span {
    width: 25px;
    height: 3px;
    background: var(--text-primary);
    transition: var(--transition);
    border-radius: 2px;
}

/* Hero Section */
.hero-section {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 80px;
    background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--bg-primary) 100%);
}

.hero-content {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: var(--spacing-2xl);
    align-items: center;
}

.profile-image-wrapper {
    position: relative;
    width: 300px;
    height: 300px;
    margin: 0 auto;
}

.profile-photo {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 50%;
    border: 5px solid var(--primary-color);
    box-shadow: var(--box-shadow);
    display: none;
}

.profile-placeholder {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background: var(--bg-secondary);
    border: 5px solid var(--primary-color);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 120px;
    color: var(--primary-color);
}

.profile-photo:not([src=""]) {
    display: block;
}

.profile-photo:not([src=""]) ~ .profile-placeholder {
    display: none;
}

.hero-text h1 {
    font-size: var(--font-size-3xl);
    margin-bottom: var(--spacing-sm);
}

.hero-subtitle {
    font-size: var(--font-size-lg);
    color: var(--primary-color);
    font-weight: 600;
    margin-bottom: var(--spacing-md);
}

.hero-description {
    font-size: var(--font-size-base);
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-lg);
}

.hero-buttons {
    display: flex;
    gap: var(--spacing-md);
    flex-wrap: wrap;
}

/* About Section */
.about-section {
    background: var(--bg-primary);
}

.about-content {
    max-width: 800px;
    margin: 0 auto;
}

.about-text h3 {
    color: var(--primary-color);
    margin-top: var(--spacing-lg);
    margin-bottom: var(--spacing-sm);
}

.about-text p {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.qualifications-list,
.activities-list {
    list-style: none;
    padding: 0;
    margin: var(--spacing-md) 0;
}

.qualifications-list li,
.activities-list li {
    padding: var(--spacing-sm) 0;
    color: var(--text-secondary);
    display: flex;
    align-items: flex-start;
    gap: var(--spacing-sm);
}

.qualifications-list li i,
.activities-list li i {
    color: var(--primary-color);
    margin-top: 4px;
    flex-shrink: 0;
}

/* Projects Section */
.projects-section {
    background: var(--bg-secondary);
}

.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: var(--spacing-xl);
}

.project-card {
    overflow: hidden;
}

.project-image-wrapper {
    width: 100%;
    height: 250px;
    overflow: hidden;
    position: relative;
    background: var(--bg-secondary);
    margin-bottom: var(--spacing-md);
}

.project-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: var(--transition);
    display: none;
}

.project-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 60px;
    color: var(--text-secondary);
    background: var(--bg-secondary);
}

.project-image:not([src=""]) {
    display: block;
}

.project-image:not([src=""]) ~ .project-placeholder {
    display: none;
}

.project-card:hover .project-image {
    transform: scale(1.1);
}

.project-content h3 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
}

.project-description {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.project-tech {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
    margin-bottom: var(--spacing-md);
}

.tech-tag {
    padding: var(--spacing-xs) var(--spacing-sm);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-size: var(--font-size-sm);
    font-weight: 600;
}

.project-links {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
}

.project-links .btn {
    flex: 1;
    min-width: 120px;
}

.project-links .btn i {
    margin-right: var(--spacing-xs);
}

/* Resume Section */
.resume-section {
    background: var(--bg-primary);
}

.resume-content {
    max-width: 900px;
    margin: 0 auto;
}

.resume-card {
    text-align: center;
    margin-bottom: var(--spacing-xl);
}

.resume-preview {
    margin-top: var(--spacing-xl);
}

.resume-details {
    display: grid;
    gap: var(--spacing-lg);
}

.resume-item h4 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
    display: flex;
    align-items: center;
    gap: var(--spacing-sm);
}

.resume-item h4 i {
    font-size: var(--font-size-lg);
}

.resume-item ul {
    list-style: none;
    padding-left: 0;
}

.resume-item ul li {
    padding: var(--spacing-xs) 0;
    color: var(--text-secondary);
    padding-left: var(--spacing-md);
    position: relative;
}

.resume-item ul li::before {
    content: '▸';
    position: absolute;
    left: 0;
    color: var(--primary-color);
}

.skills-grid {
    display: flex;
    flex-wrap: wrap;
    gap: var(--spacing-sm);
}

.skill-item {
    padding: var(--spacing-xs) var(--spacing-md);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-weight: 600;
    font-size: var(--font-size-sm);
}

/* Footer */
.footer {
    background-color: var(--bg-dark);
    color: white;
    padding: var(--spacing-xl) 0;
    text-align: center;
}

.footer-content {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-md);
    align-items: center;
}

.footer-text p {
    margin: var(--spacing-xs) 0;
    color: rgba(255, 255, 255, 0.8);
}

.footer-note {
    font-size: var(--font-size-sm);
}

.social-links {
    display: flex;
    gap: var(--spacing-lg);
    margin: var(--spacing-md) 0;
}

.social-link {
    width: 50px;
    height: 50px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.1);
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: var(--font-size-xl);
    transition: var(--transition);
}

.social-link:hover {
    background: var(--primary-color);
    transform: translateY(-3px);
    box-shadow: 0 4px 15px rgba(0, 123, 255, 0.4);
}

.repository-link {
    margin-top: var(--spacing-md);
}

.repo-link {
    color: white;
    display: inline-flex;
    align-items: center;
    gap: var(--spacing-sm);
    padding: var(--spacing-sm) var(--spacing-lg);
    background: rgba(255, 255, 255, 0.1);
    border-radius: var(--border-radius);
    transition: var(--transition);
}

.repo-link:hover {
    background: rgba(255, 255, 255, 0.2);
    transform: translateY(-2px);
}

.repo-link i {
    font-size: var(--font-size-lg);
}

/* Fade-in Animation */
.fade-in {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
}

.fade-in.visible {
    opacity: 1;
    transform: translateY(0);
}


```

Updating responsive CSS for mobile menu and mobile/tablet layouts:


```css
/* Responsive Styles - Media queries for different screen sizes */

/* Tablet */
@media (max-width: 992px) {
    .grid-3 {
        grid-template-columns: repeat(2, 1fr);
    }
    
    .grid-4 {
        grid-template-columns: repeat(2, 1fr);
    }
    
    h1 {
        font-size: var(--font-size-2xl);
    }
    
    h2 {
        font-size: var(--font-size-xl);
    }
    
    .hero-content {
        grid-template-columns: 1fr;
        text-align: center;
    }
    
    .profile-image-wrapper {
        width: 250px;
        height: 250px;
    }
    
    .projects-grid {
        grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    }
}

/* Mobile */
@media (max-width: 768px) {
    .grid-2,
    .grid-3,
    .grid-4 {
        grid-template-columns: 1fr;
    }
    
    section {
        padding: var(--spacing-xl) 0;
    }
    
    .container {
        padding: 0 var(--spacing-sm);
    }
    
    h1 {
        font-size: var(--font-size-xl);
    }
    
    h2 {
        font-size: var(--font-size-lg);
    }
    
    /* Mobile Navigation */
    .mobile-menu-toggle {
        display: flex;
    }
    
    .nav-menu {
        position: fixed;
        top: 60px;
        left: -100%;
        width: 100%;
        height: calc(100vh - 60px);
        background: var(--bg-primary);
        flex-direction: column;
        justify-content: flex-start;
        align-items: center;
        padding-top: var(--spacing-xl);
        transition: left 0.3s ease;
        box-shadow: var(--box-shadow);
    }
    
    .nav-menu.active {
        left: 0;
    }
    
    .nav-menu li {
        width: 100%;
        text-align: center;
    }
    
    .nav-link {
        display: block;
        padding: var(--spacing-md);
        width: 100%;
    }
    
    /* Hero Section Mobile */
    .hero-section {
        padding-top: 100px;
        min-height: auto;
    }
    
    .hero-content {
        grid-template-columns: 1fr;
        gap: var(--spacing-lg);
    }
    
    .profile-image-wrapper {
        width: 200px;
        height: 200px;
    }
    
    .profile-placeholder {
        font-size: 80px;
    }
    
    .hero-buttons {
        justify-content: center;
    }
    
    .hero-buttons .btn {
        flex: 1;
        min-width: 140px;
    }
    
    /* Projects Mobile */
    .projects-grid {
        grid-template-columns: 1fr;
    }
    
    .project-links {
        flex-direction: column;
    }
    
    .project-links .btn {
        width: 100%;
    }
    
    /* Resume Mobile */
    .resume-details {
        grid-template-columns: 1fr;
    }
    
    /* Footer Mobile */
    .social-links {
        flex-wrap: wrap;
        justify-content: center;
    }
    
    .footer-content {
        padding: 0 var(--spacing-sm);
    }
}

/* Small Mobile */
@media (max-width: 576px) {
    :root {
        --font-size-3xl: 36px;
        --font-size-2xl: 28px;
    }
    
    .hero-section {
        padding-top: 80px;
    }
    
    .profile-image-wrapper {
        width: 180px;
        height: 180px;
    }
    
    .profile-placeholder {
        font-size: 60px;
    }
    
    .hero-text h1 {
        font-size: var(--font-size-xl);
    }
    
    .hero-subtitle {
        font-size: var(--font-size-base);
    }
    
    .hero-description {
        font-size: var(--font-size-sm);
    }
    
    .section-title {
        font-size: var(--font-size-xl);
    }
    
    .project-image-wrapper {
        height: 200px;
    }
    
    .social-link {
        width: 45px;
        height: 45px;
        font-size: var(--font-size-lg);
    }
}


```

Updating JavaScript to handle the mobile menu toggle:


```javascript
// Main JavaScript file - Entry point for all functionality

// Wait for DOM to be fully loaded
document.addEventListener('DOMContentLoaded', function() {
    // Initialize all functionality
    initNavigation();
    initScrollEffects();
    initAnimations();
    initImagePlaceholders();
});

// Navigation functionality
function initNavigation() {
    const navbar = document.getElementById('navbar');
    const mobileMenuToggle = document.getElementById('mobileMenuToggle');
    const navMenu = document.getElementById('navMenu');
    const navLinks = document.querySelectorAll('.nav-link');
    
    // Add scroll effect to navbar
    window.addEventListener('scroll', function() {
        if (window.scrollY > 50) {
            navbar.classList.add('scrolled');
        } else {
            navbar.classList.remove('scrolled');
        }
    });
    
    // Mobile menu toggle
    if (mobileMenuToggle) {
        mobileMenuToggle.addEventListener('click', function() {
            navMenu.classList.toggle('active');
            this.classList.toggle('active');
        });
    }
    
    // Close mobile menu when clicking on a link
    navLinks.forEach(link => {
        link.addEventListener('click', function() {
            navMenu.classList.remove('active');
            if (mobileMenuToggle) {
                mobileMenuToggle.classList.remove('active');
            }
        });
    });
    
    // Smooth scroll for anchor links
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function(e) {
            const href = this.getAttribute('href');
            if (href === '#') return;
            
            e.preventDefault();
            const target = document.querySelector(href);
            if (target) {
                const offsetTop = target.offsetTop - 70; // Account for fixed navbar
                window.scrollTo({
                    top: offsetTop,
                    behavior: 'smooth'
                });
            }
        });
    });
    
    // Highlight active nav link on scroll
    window.addEventListener('scroll', function() {
        const sections = document.querySelectorAll('section[id]');
        const scrollY = window.pageYOffset;
        
        sections.forEach(section => {
            const sectionHeight = section.offsetHeight;
            const sectionTop = section.offsetTop - 100;
            const sectionId = section.getAttribute('id');
            
            if (scrollY > sectionTop && scrollY <= sectionTop + sectionHeight) {
                navLinks.forEach(link => {
                    link.classList.remove('active');
                    if (link.getAttribute('href') === `#${sectionId}`) {
                        link.classList.add('active');
                    }
                });
            }
        });
    });
}

// Scroll effects
function initScrollEffects() {
    // Add scroll reveal animations
    const observerOptions = {
        threshold: 0.1,
        rootMargin: '0px 0px -50px 0px'
    };
    
    const observer = new IntersectionObserver(function(entries) {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                entry.target.classList.add('visible');
            }
        });
    }, observerOptions);
    
    // Observe elements with fade-in class
    document.querySelectorAll('.fade-in').forEach(el => {
        observer.observe(el);
    });
}

// Handle image placeholders
function initImagePlaceholders() {
    // Check if profile photo exists
    const profilePhoto = document.getElementById('profilePhoto');
    const profilePlaceholder = document.getElementById('profilePlaceholder');
    
    if (profilePhoto && !profilePhoto.src.includes('profile-photo.jpg')) {
        // If image doesn't exist, show placeholder
        if (profilePlaceholder) {
            profilePlaceholder.style.display = 'flex';
        }
    }
    
    // Check project images
    const projectImages = document.querySelectorAll('.project-image');
    projectImages.forEach(img => {
        img.addEventListener('error', function() {
            this.style.display = 'none';
            const placeholder = this.nextElementSibling;
            if (placeholder && placeholder.classList.contains('project-placeholder')) {
                placeholder.style.display = 'flex';
            }
        });
        
        // If src is empty or placeholder, show placeholder div
        if (!img.src || img.src.includes('screenshot.jpg')) {
            img.style.display = 'none';
            const placeholder = img.nextElementSibling;
            if (placeholder && placeholder.classList.contains('project-placeholder')) {
                placeholder.style.display = 'flex';
            }
        }
    });
}

// Animation initialization
function initAnimations() {
    // Add any additional animations here
    console.log('Portfolio website initialized');
    
    // Add active class to first nav link on load
    const firstNavLink = document.querySelector('.nav-link');
    if (firstNavLink) {
        firstNavLink.classList.add('active');
    }
}


```

Adding active nav link styling and creating a README with setup instructions:


```css
/* Component Styles - Reusable UI components */

/* Buttons */
.btn {
    display: inline-block;
    padding: var(--spacing-sm) var(--spacing-lg);
    border-radius: var(--border-radius);
    font-weight: 600;
    transition: var(--transition);
    text-align: center;
    cursor: pointer;
}

.btn-primary {
    background-color: var(--primary-color);
    color: white;
}

.btn-primary:hover {
    background-color: #0056b3;
    transform: translateY(-2px);
    box-shadow: var(--box-shadow);
}

.btn-secondary {
    background-color: var(--secondary-color);
    color: white;
}

.btn-outline {
    border: 2px solid var(--primary-color);
    color: var(--primary-color);
    background: transparent;
}

.btn-outline:hover {
    background-color: var(--primary-color);
    color: white;
}

/* Cards */
.card {
    background: var(--bg-primary);
    border-radius: var(--border-radius);
    box-shadow: var(--box-shadow);
    padding: var(--spacing-lg);
    transition: var(--transition);
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

/* Navigation */
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: var(--bg-primary);
    box-shadow: var(--box-shadow);
    z-index: 1000;
    transition: var(--transition);
    padding: var(--spacing-sm) 0;
}

.navbar.scrolled {
    box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
    padding: var(--spacing-xs) 0;
}

.nav-wrapper {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: var(--font-size-xl);
    font-weight: 700;
    color: var(--primary-color);
}

.nav-menu {
    display: flex;
    gap: var(--spacing-lg);
    align-items: center;
}

.nav-link {
    color: var(--text-primary);
    font-weight: 500;
    transition: var(--transition);
    position: relative;
    padding: var(--spacing-xs) 0;
}

.nav-link:hover {
    color: var(--primary-color);
}

.nav-link::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 2px;
    background: var(--primary-color);
    transition: var(--transition);
}

.nav-link:hover::after,
.nav-link.active::after {
    width: 100%;
}

.nav-link.active {
    color: var(--primary-color);
}

.mobile-menu-toggle {
    display: none;
    flex-direction: column;
    gap: 4px;
    background: none;
    border: none;
    cursor: pointer;
    padding: var(--spacing-xs);
}

.mobile-menu-toggle span {
    width: 25px;
    height: 3px;
    background: var(--text-primary);
    transition: var(--transition);
    border-radius: 2px;
}

/* Hero Section */
.hero-section {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 80px;
    background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--bg-primary) 100%);
}

.hero-content {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: var(--spacing-2xl);
    align-items: center;
}

.profile-image-wrapper {
    position: relative;
    width: 300px;
    height: 300px;
    margin: 0 auto;
}

.profile-photo {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 50%;
    border: 5px solid var(--primary-color);
    box-shadow: var(--box-shadow);
    display: none;
}

.profile-placeholder {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background: var(--bg-secondary);
    border: 5px solid var(--primary-color);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 120px;
    color: var(--primary-color);
}

.profile-photo:not([src=""]) {
    display: block;
}

.profile-photo:not([src=""]) ~ .profile-placeholder {
    display: none;
}

.hero-text h1 {
    font-size: var(--font-size-3xl);
    margin-bottom: var(--spacing-sm);
}

.hero-subtitle {
    font-size: var(--font-size-lg);
    color: var(--primary-color);
    font-weight: 600;
    margin-bottom: var(--spacing-md);
}

.hero-description {
    font-size: var(--font-size-base);
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-lg);
}

.hero-buttons {
    display: flex;
    gap: var(--spacing-md);
    flex-wrap: wrap;
}

/* About Section */
.about-section {
    background: var(--bg-primary);
}

.about-content {
    max-width: 800px;
    margin: 0 auto;
}

.about-text h3 {
    color: var(--primary-color);
    margin-top: var(--spacing-lg);
    margin-bottom: var(--spacing-sm);
}

.about-text p {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.qualifications-list,
.activities-list {
    list-style: none;
    padding: 0;
    margin: var(--spacing-md) 0;
}

.qualifications-list li,
.activities-list li {
    padding: var(--spacing-sm) 0;
    color: var(--text-secondary);
    display: flex;
    align-items: flex-start;
    gap: var(--spacing-sm);
}

.qualifications-list li i,
.activities-list li i {
    color: var(--primary-color);
    margin-top: 4px;
    flex-shrink: 0;
}

/* Projects Section */
.projects-section {
    background: var(--bg-secondary);
}

.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: var(--spacing-xl);
}

.project-card {
    overflow: hidden;
}

.project-image-wrapper {
    width: 100%;
    height: 250px;
    overflow: hidden;
    position: relative;
    background: var(--bg-secondary);
    margin-bottom: var(--spacing-md);
}

.project-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: var(--transition);
    display: none;
}

.project-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 60px;
    color: var(--text-secondary);
    background: var(--bg-secondary);
}

.project-image:not([src=""]) {
    display: block;
}

.project-image:not([src=""]) ~ .project-placeholder {
    display: none;
}

.project-card:hover .project-image {
    transform: scale(1.1);
}

.project-content h3 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
}

.project-description {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.project-tech {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
    margin-bottom: var(--spacing-md);
}

.tech-tag {
    padding: var(--spacing-xs) var(--spacing-sm);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-size: var(--font-size-sm);
    font-weight: 600;
}

.project-links {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
}

.project-links .btn {
    flex: 1;
    min-width: 120px;
}

.project-links .btn i {
    margin-right: var(--spacing-xs);
}

/* Resume Section */
.resume-section {
    background: var(--bg-primary);
}

.resume-content {
    max-width: 900px;
    margin: 0 auto;
}

.resume-card {
    text-align: center;
    margin-bottom: var(--spacing-xl);
}

.resume-preview {
    margin-top: var(--spacing-xl);
}

.resume-details {
    display: grid;
    gap: var(--spacing-lg);
}

.resume-item h4 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
    display: flex;
    align-items: center;
    gap: var(--spacing-sm);
}

.resume-item h4 i {
    font-size: var(--font-size-lg);
}

.resume-item ul {
    list-style: none;
    padding-left: 0;
}

.resume-item ul li {
    padding: var(--spacing-xs) 0;
    color: var(--text-secondary);
    padding-left: var(--spacing-md);
    position: relative;
}

.resume-item ul li::before {
    content: '▸';
    position: absolute;
    left: 0;
    color: var(--primary-color);
}

.skills-grid {
    display: flex;
    flex-wrap: wrap;
    gap: var(--spacing-sm);
}

.skill-item {
    padding: var(--spacing-xs) var(--spacing-md);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-weight: 600;
    font-size: var(--font-size-sm);
}

/* Footer */
.footer {
    background-color: var(--bg-dark);
    color: white;
    padding: var(--spacing-xl) 0;
    text-align: center;
}

.footer-content {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-md);
    align-items: center;
}

.footer-text p {
    margin: var(--spacing-xs) 0;
    color: rgba(255, 255, 255, 0.8);
}

.footer-note {
    font-size: var(--font-size-sm);
}

.social-links {
    display: flex;
    gap: var(--spacing-lg);
    margin: var(--spacing-md) 0;
}

.social-link {
    width: 50px;
    height: 50px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.1);
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: var(--font-size-xl);
    transition: var(--transition);
}

.social-link:hover {
    background: var(--primary-color);
    transform: translateY(-3px);
    box-shadow: 0 4px 15px rgba(0, 123, 255, 0.4);
}

.repository-link {
    margin-top: var(--spacing-md);
}

.repo-link {
    color: white;
    display: inline-flex;
    align-items: center;
    gap: var(--spacing-sm);
    padding: var(--spacing-sm) var(--spacing-lg);
    background: rgba(255, 255, 255, 0.1);
    border-radius: var(--border-radius);
    transition: var(--transition);
}

.repo-link:hover {
    background: rgba(255, 255, 255, 0.2);
    transform: translateY(-2px);
}

.repo-link i {
    font-size: var(--font-size-lg);
}

/* Fade-in Animation */
.fade-in {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
}

.fade-in.visible {
    opacity: 1;
    transform: translateY(0);
}


```

```markdown
# Portfolio Website Setup Guide

## Quick Start

1. **Customize Your Information**
   - Update `index.html` with your personal information:
     - Replace "Your Name" with your actual name
     - Update profile photo path in the hero section
     - Modify About section with your background, qualifications, and activities
     - Update project descriptions and links
     - Add your social media links in the footer

2. **Add Your Images**
   - Place your profile photo at: `assets/images/profile-photo.jpg`
   - Place Project 1 screenshot at: `assets/images/project1-screenshot.jpg`
   - Place Project 2 (Hour of Code) screenshot at: `assets/images/project2-hour-of-code.jpg`
   - If images are not available, placeholder icons will be shown automatically

3. **Update Social Links**
   In the footer section of `index.html`, update these links:
   ```html
   <a href="https://github.com/yourusername" ...>  <!-- Your GitHub -->
   <a href="https://www.codecademy.com/profiles/yourusername" ...>  <!-- Your Codecademy -->
   <a href="https://github.com/yourusername/portfolio-website" ...>  <!-- Repository link -->
   ```

4. **Add Resume (Optional)**
   - Place your resume PDF at: `assets/resume.pdf`
   - Or remove the download link if you don't have one

5. **Customize Colors**
   - Edit `css/variables.css` to change the color scheme
   - Update `--primary-color`, `--secondary-color`, etc.

## File Structure

```
portfolio/
├── index.html              # Main HTML file
├── css/
│   ├── reset.css          # Browser normalization
│   ├── variables.css      # Design tokens (colors, fonts)
│   ├── base.css           # Base element styles
│   ├── components.css     # Component styles
│   ├── layout.css         # Layout utilities
│   └── responsive.css     # Mobile/tablet styles
├── js/
│   └── main.js            # JavaScript functionality
├── assets/
│   ├── images/            # Your images go here
│   ├── icons/             # Icon files
│   └── fonts/             # Custom fonts
└── README.md              # Project documentation
```

## Features Included

✅ Responsive design (mobile, tablet, desktop)
✅ Smooth scrolling navigation
✅ Mobile hamburger menu
✅ Scroll animations
✅ Social media icons (GitHub, Codecademy, LinkedIn)
✅ Repository link in footer
✅ Project showcase with images
✅ About section with qualifications
✅ Resume section
✅ Clean, modular code structure

## Testing

1. Open `index.html` in your web browser
2. Test navigation links
3. Test mobile menu on smaller screens
4. Verify all links work correctly
5. Check that images load (or placeholders show)

## Deployment

Once ready, you can deploy to:
- GitHub Pages
- Netlify
- Vercel
- Any static hosting service

Make sure your GitHub repository is public if you want others to access it!

```

Portfolio website is complete with all required features. Summary:

## Completed features

### Pages and sections
1. Home page — Hero section with profile photo placeholder and introduction text
2. About page — Background, qualifications, and activities sections
3. Projects page — Project 1 and Project 2 (Hour of Code) with image placeholders, descriptions, and tech tags
4. Resume section — Download link and quick overview

### Navigation and footer
- Fixed navigation bar with smooth scrolling
- Mobile hamburger menu
- Footer with:
  - GitHub icon/link
  - Codecademy icon/link
  - LinkedIn icon/link (bonus)
  - Repository link to GitHub

### Design and functionality
- Responsive design for mobile, tablet, and desktop
- Scroll animations (fade-in effects)
- Active navigation link highlighting
- Image placeholders (shows icons when images aren't available)
- Modular CSS structure (separate files for reset, variables, base, components, layout, responsive)
- Clean JavaScript with organized functions

## Next steps

1. Customize content:
   - Replace "Your Name" with your name
   - Update the About section with your details
   - Add your project descriptions and links
   - Update social media URLs in the footer

2. Add images:
   - `assets/images/profile-photo.jpg` — Your profile photo
   - `assets/images/project1-screenshot.jpg` — Project 1 screenshot
   - `assets/images/project2-hour-of-code.jpg` — Project 2 screenshot

3. Update links:
   - GitHub profile URL
   - Codecademy profile URL
   - Repository URL
   - Project demo/code links

4. Optional:
   - Add `assets/resume.pdf` if you have one
   - Customize colors in `css/variables.css`

The website is ready to use. Open `index.html` in your browser to view it. All code is modular and organized for easy maintenance.

Need help customizing any section or adding features?

---

**User**

this is my profile-photo

---

**Cursor**

Checking the assets/images folder, then updating the HTML to use your profile photo.


The HTML is already set to use your profile photo. Save the image file to the correct location:

1. Save your profile photo as `profile-photo.jpg` in the `assets/images/` folder.
2. The path in the HTML is already set to `assets/images/profile-photo.jpg`.

If you need help, I can:
- Update the image path if you use a different filename
- Adjust the styling for the profile photo
- Add image optimization tips

Once the image is saved, it will display automatically on the homepage. The placeholder icon will show until the image is added.

Do you want me to adjust anything else for the profile photo section?

---

**User**

yes

---

**Cursor**


Checking if the profile photo is saved, then testing the website to see how it looks.



Checking available browser tools to test the website and verify the profile photo displays correctly:



Reviewing the browser tool schemas, then testing the website:



Opening the website in the browser to test it:



Starting a local web server to test the website:



Navigating to the local server and checking the website:



The server started in the wrong directory. Navigating directly to index.html:



Restarting the server from the correct directory:



Navigating to the website again:



Enhancing the profile photo styling and adding image optimization tips. Verifying the current setup:



Enhancing the profile photo styling for better display and adding image optimization:



Enhancing the profile photo styling for a more polished look:


```css
/* Component Styles - Reusable UI components */

/* Buttons */
.btn {
    display: inline-block;
    padding: var(--spacing-sm) var(--spacing-lg);
    border-radius: var(--border-radius);
    font-weight: 600;
    transition: var(--transition);
    text-align: center;
    cursor: pointer;
}

.btn-primary {
    background-color: var(--primary-color);
    color: white;
}

.btn-primary:hover {
    background-color: #0056b3;
    transform: translateY(-2px);
    box-shadow: var(--box-shadow);
}

.btn-secondary {
    background-color: var(--secondary-color);
    color: white;
}

.btn-outline {
    border: 2px solid var(--primary-color);
    color: var(--primary-color);
    background: transparent;
}

.btn-outline:hover {
    background-color: var(--primary-color);
    color: white;
}

/* Cards */
.card {
    background: var(--bg-primary);
    border-radius: var(--border-radius);
    box-shadow: var(--box-shadow);
    padding: var(--spacing-lg);
    transition: var(--transition);
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

/* Navigation */
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: var(--bg-primary);
    box-shadow: var(--box-shadow);
    z-index: 1000;
    transition: var(--transition);
    padding: var(--spacing-sm) 0;
}

.navbar.scrolled {
    box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
    padding: var(--spacing-xs) 0;
}

.nav-wrapper {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: var(--font-size-xl);
    font-weight: 700;
    color: var(--primary-color);
}

.nav-menu {
    display: flex;
    gap: var(--spacing-lg);
    align-items: center;
}

.nav-link {
    color: var(--text-primary);
    font-weight: 500;
    transition: var(--transition);
    position: relative;
    padding: var(--spacing-xs) 0;
}

.nav-link:hover {
    color: var(--primary-color);
}

.nav-link::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 2px;
    background: var(--primary-color);
    transition: var(--transition);
}

.nav-link:hover::after,
.nav-link.active::after {
    width: 100%;
}

.nav-link.active {
    color: var(--primary-color);
}

.mobile-menu-toggle {
    display: none;
    flex-direction: column;
    gap: 4px;
    background: none;
    border: none;
    cursor: pointer;
    padding: var(--spacing-xs);
}

.mobile-menu-toggle span {
    width: 25px;
    height: 3px;
    background: var(--text-primary);
    transition: var(--transition);
    border-radius: 2px;
}

/* Hero Section */
.hero-section {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 80px;
    background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--bg-primary) 100%);
}

.hero-content {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: var(--spacing-2xl);
    align-items: center;
}

.profile-image-wrapper {
    position: relative;
    width: 300px;
    height: 300px;
    margin: 0 auto;
    transition: var(--transition);
}

.profile-image-wrapper::before {
    content: '';
    position: absolute;
    top: -10px;
    left: -10px;
    right: -10px;
    bottom: -10px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--primary-color), var(--accent-color));
    opacity: 0;
    transition: var(--transition);
    z-index: -1;
}

.profile-image-wrapper:hover::before {
    opacity: 0.2;
}

.profile-image-wrapper:hover {
    transform: scale(1.05);
}

.profile-photo {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 50%;
    border: 5px solid var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.3);
    display: none;
    transition: var(--transition);
    background: var(--bg-primary);
}

.profile-photo:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.4);
    border-color: var(--accent-color);
}

.profile-placeholder {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--bg-secondary), var(--bg-primary));
    border: 5px solid var(--primary-color);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 120px;
    color: var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.2);
    transition: var(--transition);
}

.profile-placeholder:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.3);
    transform: scale(1.05);
}

.profile-photo:not([src=""]) {
    display: block;
}

.profile-photo:not([src=""]) ~ .profile-placeholder {
    display: none;
}

/* Ensure image loads properly */
.profile-photo[src*="profile-photo"] {
    display: block;
}

.profile-photo[src*="profile-photo"] ~ .profile-placeholder {
    display: none;
}

.hero-text h1 {
    font-size: var(--font-size-3xl);
    margin-bottom: var(--spacing-sm);
}

.hero-subtitle {
    font-size: var(--font-size-lg);
    color: var(--primary-color);
    font-weight: 600;
    margin-bottom: var(--spacing-md);
}

.hero-description {
    font-size: var(--font-size-base);
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-lg);
}

.hero-buttons {
    display: flex;
    gap: var(--spacing-md);
    flex-wrap: wrap;
}

/* About Section */
.about-section {
    background: var(--bg-primary);
}

.about-content {
    max-width: 800px;
    margin: 0 auto;
}

.about-text h3 {
    color: var(--primary-color);
    margin-top: var(--spacing-lg);
    margin-bottom: var(--spacing-sm);
}

.about-text p {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.qualifications-list,
.activities-list {
    list-style: none;
    padding: 0;
    margin: var(--spacing-md) 0;
}

.qualifications-list li,
.activities-list li {
    padding: var(--spacing-sm) 0;
    color: var(--text-secondary);
    display: flex;
    align-items: flex-start;
    gap: var(--spacing-sm);
}

.qualifications-list li i,
.activities-list li i {
    color: var(--primary-color);
    margin-top: 4px;
    flex-shrink: 0;
}

/* Projects Section */
.projects-section {
    background: var(--bg-secondary);
}

.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: var(--spacing-xl);
}

.project-card {
    overflow: hidden;
}

.project-image-wrapper {
    width: 100%;
    height: 250px;
    overflow: hidden;
    position: relative;
    background: var(--bg-secondary);
    margin-bottom: var(--spacing-md);
}

.project-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: var(--transition);
    display: none;
}

.project-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 60px;
    color: var(--text-secondary);
    background: var(--bg-secondary);
}

.project-image:not([src=""]) {
    display: block;
}

.project-image:not([src=""]) ~ .project-placeholder {
    display: none;
}

.project-card:hover .project-image {
    transform: scale(1.1);
}

.project-content h3 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
}

.project-description {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.project-tech {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
    margin-bottom: var(--spacing-md);
}

.tech-tag {
    padding: var(--spacing-xs) var(--spacing-sm);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-size: var(--font-size-sm);
    font-weight: 600;
}

.project-links {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
}

.project-links .btn {
    flex: 1;
    min-width: 120px;
}

.project-links .btn i {
    margin-right: var(--spacing-xs);
}

/* Resume Section */
.resume-section {
    background: var(--bg-primary);
}

.resume-content {
    max-width: 900px;
    margin: 0 auto;
}

.resume-card {
    text-align: center;
    margin-bottom: var(--spacing-xl);
}

.resume-preview {
    margin-top: var(--spacing-xl);
}

.resume-details {
    display: grid;
    gap: var(--spacing-lg);
}

.resume-item h4 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
    display: flex;
    align-items: center;
    gap: var(--spacing-sm);
}

.resume-item h4 i {
    font-size: var(--font-size-lg);
}

.resume-item ul {
    list-style: none;
    padding-left: 0;
}

.resume-item ul li {
    padding: var(--spacing-xs) 0;
    color: var(--text-secondary);
    padding-left: var(--spacing-md);
    position: relative;
}

.resume-item ul li::before {
    content: '▸';
    position: absolute;
    left: 0;
    color: var(--primary-color);
}

.skills-grid {
    display: flex;
    flex-wrap: wrap;
    gap: var(--spacing-sm);
}

.skill-item {
    padding: var(--spacing-xs) var(--spacing-md);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-weight: 600;
    font-size: var(--font-size-sm);
}

/* Footer */
.footer {
    background-color: var(--bg-dark);
    color: white;
    padding: var(--spacing-xl) 0;
    text-align: center;
}

.footer-content {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-md);
    align-items: center;
}

.footer-text p {
    margin: var(--spacing-xs) 0;
    color: rgba(255, 255, 255, 0.8);
}

.footer-note {
    font-size: var(--font-size-sm);
}

.social-links {
    display: flex;
    gap: var(--spacing-lg);
    margin: var(--spacing-md) 0;
}

.social-link {
    width: 50px;
    height: 50px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.1);
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: var(--font-size-xl);
    transition: var(--transition);
}

.social-link:hover {
    background: var(--primary-color);
    transform: translateY(-3px);
    box-shadow: 0 4px 15px rgba(0, 123, 255, 0.4);
}

.repository-link {
    margin-top: var(--spacing-md);
}

.repo-link {
    color: white;
    display: inline-flex;
    align-items: center;
    gap: var(--spacing-sm);
    padding: var(--spacing-sm) var(--spacing-lg);
    background: rgba(255, 255, 255, 0.1);
    border-radius: var(--border-radius);
    transition: var(--transition);
}

.repo-link:hover {
    background: rgba(255, 255, 255, 0.2);
    transform: translateY(-2px);
}

.repo-link i {
    font-size: var(--font-size-lg);
}

/* Fade-in Animation */
.fade-in {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
}

.fade-in.visible {
    opacity: 1;
    transform: translateY(0);
}


```


Updating the JavaScript to better handle profile photo loading and adding image optimization tips:


```javascript
// Main JavaScript file - Entry point for all functionality

// Wait for DOM to be fully loaded
document.addEventListener('DOMContentLoaded', function() {
    // Initialize all functionality
    initNavigation();
    initScrollEffects();
    initAnimations();
    initImagePlaceholders();
});

// Navigation functionality
function initNavigation() {
    const navbar = document.getElementById('navbar');
    const mobileMenuToggle = document.getElementById('mobileMenuToggle');
    const navMenu = document.getElementById('navMenu');
    const navLinks = document.querySelectorAll('.nav-link');
    
    // Add scroll effect to navbar
    window.addEventListener('scroll', function() {
        if (window.scrollY > 50) {
            navbar.classList.add('scrolled');
        } else {
            navbar.classList.remove('scrolled');
        }
    });
    
    // Mobile menu toggle
    if (mobileMenuToggle) {
        mobileMenuToggle.addEventListener('click', function() {
            navMenu.classList.toggle('active');
            this.classList.toggle('active');
        });
    }
    
    // Close mobile menu when clicking on a link
    navLinks.forEach(link => {
        link.addEventListener('click', function() {
            navMenu.classList.remove('active');
            if (mobileMenuToggle) {
                mobileMenuToggle.classList.remove('active');
            }
        });
    });
    
    // Smooth scroll for anchor links
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function(e) {
            const href = this.getAttribute('href');
            if (href === '#') return;
            
            e.preventDefault();
            const target = document.querySelector(href);
            if (target) {
                const offsetTop = target.offsetTop - 70; // Account for fixed navbar
                window.scrollTo({
                    top: offsetTop,
                    behavior: 'smooth'
                });
            }
        });
    });
    
    // Highlight active nav link on scroll
    window.addEventListener('scroll', function() {
        const sections = document.querySelectorAll('section[id]');
        const scrollY = window.pageYOffset;
        
        sections.forEach(section => {
            const sectionHeight = section.offsetHeight;
            const sectionTop = section.offsetTop - 100;
            const sectionId = section.getAttribute('id');
            
            if (scrollY > sectionTop && scrollY <= sectionTop + sectionHeight) {
                navLinks.forEach(link => {
                    link.classList.remove('active');
                    if (link.getAttribute('href') === `#${sectionId}`) {
                        link.classList.add('active');
                    }
                });
            }
        });
    });
}

// Scroll effects
function initScrollEffects() {
    // Add scroll reveal animations
    const observerOptions = {
        threshold: 0.1,
        rootMargin: '0px 0px -50px 0px'
    };
    
    const observer = new IntersectionObserver(function(entries) {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                entry.target.classList.add('visible');
            }
        });
    }, observerOptions);
    
    // Observe elements with fade-in class
    document.querySelectorAll('.fade-in').forEach(el => {
        observer.observe(el);
    });
}

// Handle image placeholders
function initImagePlaceholders() {
    // Check if profile photo exists
    const profilePhoto = document.getElementById('profilePhoto');
    const profilePlaceholder = document.getElementById('profilePlaceholder');
    
    if (profilePhoto) {
        // Try to load the image
        const img = new Image();
        img.onload = function() {
            // Image loaded successfully
            profilePhoto.style.display = 'block';
            if (profilePlaceholder) {
                profilePlaceholder.style.display = 'none';
            }
        };
        img.onerror = function() {
            // Image failed to load, show placeholder
            profilePhoto.style.display = 'none';
            if (profilePlaceholder) {
                profilePlaceholder.style.display = 'flex';
            }
        };
        img.src = profilePhoto.src;
    }
    
    // Check project images
    const projectImages = document.querySelectorAll('.project-image');
    projectImages.forEach(img => {
        img.addEventListener('error', function() {
            this.style.display = 'none';
            const placeholder = this.nextElementSibling;
            if (placeholder && placeholder.classList.contains('project-placeholder')) {
                placeholder.style.display = 'flex';
            }
        });
        
        img.addEventListener('load', function() {
            // Image loaded successfully
            this.style.display = 'block';
            const placeholder = this.nextElementSibling;
            if (placeholder && placeholder.classList.contains('project-placeholder')) {
                placeholder.style.display = 'none';
            }
        });
        
        // Check if image source is valid
        if (img.src && !img.src.includes('screenshot.jpg') && img.complete) {
            // Image already loaded
            img.style.display = 'block';
            const placeholder = img.nextElementSibling;
            if (placeholder && placeholder.classList.contains('project-placeholder')) {
                placeholder.style.display = 'none';
            }
        }
    });
}

// Animation initialization
function initAnimations() {
    // Add any additional animations here
    console.log('Portfolio website initialized');
    
    // Add active class to first nav link on load
    const firstNavLink = document.querySelector('.nav-link');
    if (firstNavLink) {
        firstNavLink.classList.add('active');
    }
}


```

```markdown
# Image Setup Guide

## Profile Photo Setup

### Recommended Image Specifications:
- **Format**: JPG or PNG
- **Size**: 300x300 pixels (or square aspect ratio)
- **File Size**: Under 200KB for faster loading
- **Location**: Save as `assets/images/profile-photo.jpg`

### Steps to Add Your Profile Photo:

1. **Prepare Your Image**:
   - Crop your photo to a square (1:1 aspect ratio)
   - Resize to approximately 300x300 pixels
   - Optimize the file size (use tools like TinyPNG or ImageOptim)

2. **Save the Image**:
   - Place your image in: `assets/images/profile-photo.jpg`
   - Or update the path in `index.html` if you use a different name/format

3. **Supported Formats**:
   - `.jpg` / `.jpeg` (recommended for photos)
   - `.png` (good for images with transparency)
   - `.webp` (modern format, smaller file size)

### Image Optimization Tips:

**For Best Performance:**
- Use JPG for photos (smaller file size)
- Use PNG for images with transparency
- Compress images before uploading
- Recommended tools:
  - [TinyPNG](https://tinypng.com/) - Online image compression
  - [Squoosh](https://squoosh.app/) - Google's image optimizer
  - [ImageOptim](https://imageoptim.com/) - Desktop app

**Quick Resize Commands:**
- Online: Use [Photopea](https://www.photopea.com/) or [Canva](https://www.canva.com/)
- Windows: Use Paint 3D or Photos app
- Mac: Use Preview app

### Current Setup:
The website is configured to:
- ✅ Automatically show a placeholder icon if the image is missing
- ✅ Display your photo in a circular frame with a border
- ✅ Include hover effects for better interactivity
- ✅ Responsive sizing for mobile devices

### Troubleshooting:

**Image not showing?**
1. Check the file path: `assets/images/profile-photo.jpg`
2. Verify the filename matches exactly (case-sensitive on some servers)
3. Check browser console for 404 errors
4. Ensure the image file isn't corrupted

**Image looks stretched or distorted?**
- Make sure your image is square (1:1 aspect ratio)
- The CSS uses `object-fit: cover` which crops to fit
- Best results with 300x300px or larger square images

**Want to use a different filename?**
Update line 48 in `index.html`:
```html
<img src="assets/images/your-filename.jpg" alt="Profile Photo" ...>
```

```


Enhanced the profile photo section. Updates:

## Profile photo enhancements

### Visual improvements
1. Hover effects: subtle scale and glow on hover
2. Shadow: deeper shadow for depth
3. Gradient border effect: subtle gradient on hover
4. Smooth transitions: animations for interactions

### Technical improvements
1. Image loading: JavaScript checks if the image loads and shows the placeholder if it fails
2. Error handling: graceful fallback if the image is missing
3. Performance: optimized CSS for smooth rendering

### Documentation
Created `IMAGE_GUIDE.md` with:
- Image specifications (300x300px, square format)
- Step-by-step setup instructions
- Optimization tips and tools
- Troubleshooting guide

## Next steps

1. Save your profile photo:
   - Save it as `profile-photo.jpg` in the `assets/images/` folder
   - Recommended: 300x300px square image
   - Format: JPG or PNG

2. The website will automatically:
   - Display your photo when it's added
   - Show a placeholder icon until the image is available
   - Apply the enhanced styling and hover effects

The profile photo section is ready. Once you add your image file, it will display with the new styling and effects.

Need help with anything else for your portfolio?

---

**User**

add this photo for my profilephoto section

---

**Cursor**


Checking the images folder, then updating the HTML to use your profile photo.



The image file isn't in the folder yet. Here's how to add it:

- Save the image as `profile-photo.jpg` in `assets/images/`.
- The HTML already points to `assets/images/profile-photo.jpg`, so it will display once the file is there.

If you prefer a different filename or format, I can update the HTML path. Creating a quick reference file with these steps:


```plaintext
PROFILE PHOTO SETUP
===================

To add your profile photo:

1. Save your image file here in this folder (assets/images/)
2. Name it exactly: profile-photo.jpg
3. Recommended size: 300x300 pixels (square)
4. Supported formats: .jpg, .jpeg, .png

The website will automatically display your photo once the file is saved!

If you use a different filename, update line 48 in index.html:
<img src="assets/images/your-filename.jpg" ...>

```


Setup is ready. The HTML is configured to display your profile photo.

## To add your profile photo:

1. Save your image file to: `assets/images/profile-photo.jpg`
   - Right-click the image you shared → Save As
   - Navigate to the `assets/images/` folder
   - Save it as `profile-photo.jpg`

2. The website will automatically:
   - Display your photo in a circular frame
   - Show hover effects
   - Work on all devices (mobile, tablet, desktop)

## Alternative options:

If you want to use a different filename or format, I can update the HTML. For example:
- `profile-photo.png`
- `my-photo.jpg`
- Any other name you prefer

Once you save the image file, refresh your browser and your profile photo will appear with the styling and effects.

Need help with anything else for your portfolio?

---

**User**

Center the image perfectly.

---

**Cursor**


Updating the HTML to use `profile-photo.jpeg` and centering the profile photo.



Ensuring the profile photo is perfectly centered. Updating the CSS:


```css
/* Component Styles - Reusable UI components */

/* Buttons */
.btn {
    display: inline-block;
    padding: var(--spacing-sm) var(--spacing-lg);
    border-radius: var(--border-radius);
    font-weight: 600;
    transition: var(--transition);
    text-align: center;
    cursor: pointer;
}

.btn-primary {
    background-color: var(--primary-color);
    color: white;
}

.btn-primary:hover {
    background-color: #0056b3;
    transform: translateY(-2px);
    box-shadow: var(--box-shadow);
}

.btn-secondary {
    background-color: var(--secondary-color);
    color: white;
}

.btn-outline {
    border: 2px solid var(--primary-color);
    color: var(--primary-color);
    background: transparent;
}

.btn-outline:hover {
    background-color: var(--primary-color);
    color: white;
}

/* Cards */
.card {
    background: var(--bg-primary);
    border-radius: var(--border-radius);
    box-shadow: var(--box-shadow);
    padding: var(--spacing-lg);
    transition: var(--transition);
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

/* Navigation */
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: var(--bg-primary);
    box-shadow: var(--box-shadow);
    z-index: 1000;
    transition: var(--transition);
    padding: var(--spacing-sm) 0;
}

.navbar.scrolled {
    box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
    padding: var(--spacing-xs) 0;
}

.nav-wrapper {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: var(--font-size-xl);
    font-weight: 700;
    color: var(--primary-color);
}

.nav-menu {
    display: flex;
    gap: var(--spacing-lg);
    align-items: center;
}

.nav-link {
    color: var(--text-primary);
    font-weight: 500;
    transition: var(--transition);
    position: relative;
    padding: var(--spacing-xs) 0;
}

.nav-link:hover {
    color: var(--primary-color);
}

.nav-link::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 2px;
    background: var(--primary-color);
    transition: var(--transition);
}

.nav-link:hover::after,
.nav-link.active::after {
    width: 100%;
}

.nav-link.active {
    color: var(--primary-color);
}

.mobile-menu-toggle {
    display: none;
    flex-direction: column;
    gap: 4px;
    background: none;
    border: none;
    cursor: pointer;
    padding: var(--spacing-xs);
}

.mobile-menu-toggle span {
    width: 25px;
    height: 3px;
    background: var(--text-primary);
    transition: var(--transition);
    border-radius: 2px;
}

/* Hero Section */
.hero-section {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 80px;
    background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--bg-primary) 100%);
}

.hero-content {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: var(--spacing-2xl);
    align-items: center;
}

.profile-image-wrapper {
    position: relative;
    width: 300px;
    height: 300px;
    margin: 0 auto;
    transition: var(--transition);
    display: flex;
    align-items: center;
    justify-content: center;
}

.profile-image-wrapper::before {
    content: '';
    position: absolute;
    top: -10px;
    left: -10px;
    right: -10px;
    bottom: -10px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--primary-color), var(--accent-color));
    opacity: 0;
    transition: var(--transition);
    z-index: -1;
}

.profile-image-wrapper:hover::before {
    opacity: 0.2;
}

.profile-image-wrapper:hover {
    transform: scale(1.05);
}

.profile-photo {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 50%;
    border: 5px solid var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.3);
    display: none;
    transition: var(--transition);
    background: var(--bg-primary);
}

.profile-photo:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.4);
    border-color: var(--accent-color);
}

.profile-placeholder {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--bg-secondary), var(--bg-primary));
    border: 5px solid var(--primary-color);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 120px;
    color: var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.2);
    transition: var(--transition);
}

.profile-placeholder:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.3);
    transform: scale(1.05);
}

.profile-photo:not([src=""]) {
    display: block;
}

.profile-photo:not([src=""]) ~ .profile-placeholder {
    display: none;
}

/* Ensure image loads properly */
.profile-photo[src*="profile-photo"] {
    display: block;
}

.profile-photo[src*="profile-photo"] ~ .profile-placeholder {
    display: none;
}

.hero-text h1 {
    font-size: var(--font-size-3xl);
    margin-bottom: var(--spacing-sm);
}

.hero-subtitle {
    font-size: var(--font-size-lg);
    color: var(--primary-color);
    font-weight: 600;
    margin-bottom: var(--spacing-md);
}

.hero-description {
    font-size: var(--font-size-base);
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-lg);
}

.hero-buttons {
    display: flex;
    gap: var(--spacing-md);
    flex-wrap: wrap;
}

/* About Section */
.about-section {
    background: var(--bg-primary);
}

.about-content {
    max-width: 800px;
    margin: 0 auto;
}

.about-text h3 {
    color: var(--primary-color);
    margin-top: var(--spacing-lg);
    margin-bottom: var(--spacing-sm);
}

.about-text p {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.qualifications-list,
.activities-list {
    list-style: none;
    padding: 0;
    margin: var(--spacing-md) 0;
}

.qualifications-list li,
.activities-list li {
    padding: var(--spacing-sm) 0;
    color: var(--text-secondary);
    display: flex;
    align-items: flex-start;
    gap: var(--spacing-sm);
}

.qualifications-list li i,
.activities-list li i {
    color: var(--primary-color);
    margin-top: 4px;
    flex-shrink: 0;
}

/* Projects Section */
.projects-section {
    background: var(--bg-secondary);
}

.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: var(--spacing-xl);
}

.project-card {
    overflow: hidden;
}

.project-image-wrapper {
    width: 100%;
    height: 250px;
    overflow: hidden;
    position: relative;
    background: var(--bg-secondary);
    margin-bottom: var(--spacing-md);
}

.project-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: var(--transition);
    display: none;
}

.project-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 60px;
    color: var(--text-secondary);
    background: var(--bg-secondary);
}

.project-image:not([src=""]) {
    display: block;
}

.project-image:not([src=""]) ~ .project-placeholder {
    display: none;
}

.project-card:hover .project-image {
    transform: scale(1.1);
}

.project-content h3 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
}

.project-description {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.project-tech {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
    margin-bottom: var(--spacing-md);
}

.tech-tag {
    padding: var(--spacing-xs) var(--spacing-sm);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-size: var(--font-size-sm);
    font-weight: 600;
}

.project-links {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
}

.project-links .btn {
    flex: 1;
    min-width: 120px;
}

.project-links .btn i {
    margin-right: var(--spacing-xs);
}

/* Resume Section */
.resume-section {
    background: var(--bg-primary);
}

.resume-content {
    max-width: 900px;
    margin: 0 auto;
}

.resume-card {
    text-align: center;
    margin-bottom: var(--spacing-xl);
}

.resume-preview {
    margin-top: var(--spacing-xl);
}

.resume-details {
    display: grid;
    gap: var(--spacing-lg);
}

.resume-item h4 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
    display: flex;
    align-items: center;
    gap: var(--spacing-sm);
}

.resume-item h4 i {
    font-size: var(--font-size-lg);
}

.resume-item ul {
    list-style: none;
    padding-left: 0;
}

.resume-item ul li {
    padding: var(--spacing-xs) 0;
    color: var(--text-secondary);
    padding-left: var(--spacing-md);
    position: relative;
}

.resume-item ul li::before {
    content: '▸';
    position: absolute;
    left: 0;
    color: var(--primary-color);
}

.skills-grid {
    display: flex;
    flex-wrap: wrap;
    gap: var(--spacing-sm);
}

.skill-item {
    padding: var(--spacing-xs) var(--spacing-md);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-weight: 600;
    font-size: var(--font-size-sm);
}

/* Footer */
.footer {
    background-color: var(--bg-dark);
    color: white;
    padding: var(--spacing-xl) 0;
    text-align: center;
}

.footer-content {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-md);
    align-items: center;
}

.footer-text p {
    margin: var(--spacing-xs) 0;
    color: rgba(255, 255, 255, 0.8);
}

.footer-note {
    font-size: var(--font-size-sm);
}

.social-links {
    display: flex;
    gap: var(--spacing-lg);
    margin: var(--spacing-md) 0;
}

.social-link {
    width: 50px;
    height: 50px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.1);
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: var(--font-size-xl);
    transition: var(--transition);
}

.social-link:hover {
    background: var(--primary-color);
    transform: translateY(-3px);
    box-shadow: 0 4px 15px rgba(0, 123, 255, 0.4);
}

.repository-link {
    margin-top: var(--spacing-md);
}

.repo-link {
    color: white;
    display: inline-flex;
    align-items: center;
    gap: var(--spacing-sm);
    padding: var(--spacing-sm) var(--spacing-lg);
    background: rgba(255, 255, 255, 0.1);
    border-radius: var(--border-radius);
    transition: var(--transition);
}

.repo-link:hover {
    background: rgba(255, 255, 255, 0.2);
    transform: translateY(-2px);
}

.repo-link i {
    font-size: var(--font-size-lg);
}

/* Fade-in Animation */
.fade-in {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
}

.fade-in.visible {
    opacity: 1;
    transform: translateY(0);
}


```

```css
/* Component Styles - Reusable UI components */

/* Buttons */
.btn {
    display: inline-block;
    padding: var(--spacing-sm) var(--spacing-lg);
    border-radius: var(--border-radius);
    font-weight: 600;
    transition: var(--transition);
    text-align: center;
    cursor: pointer;
}

.btn-primary {
    background-color: var(--primary-color);
    color: white;
}

.btn-primary:hover {
    background-color: #0056b3;
    transform: translateY(-2px);
    box-shadow: var(--box-shadow);
}

.btn-secondary {
    background-color: var(--secondary-color);
    color: white;
}

.btn-outline {
    border: 2px solid var(--primary-color);
    color: var(--primary-color);
    background: transparent;
}

.btn-outline:hover {
    background-color: var(--primary-color);
    color: white;
}

/* Cards */
.card {
    background: var(--bg-primary);
    border-radius: var(--border-radius);
    box-shadow: var(--box-shadow);
    padding: var(--spacing-lg);
    transition: var(--transition);
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

/* Navigation */
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: var(--bg-primary);
    box-shadow: var(--box-shadow);
    z-index: 1000;
    transition: var(--transition);
    padding: var(--spacing-sm) 0;
}

.navbar.scrolled {
    box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
    padding: var(--spacing-xs) 0;
}

.nav-wrapper {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: var(--font-size-xl);
    font-weight: 700;
    color: var(--primary-color);
}

.nav-menu {
    display: flex;
    gap: var(--spacing-lg);
    align-items: center;
}

.nav-link {
    color: var(--text-primary);
    font-weight: 500;
    transition: var(--transition);
    position: relative;
    padding: var(--spacing-xs) 0;
}

.nav-link:hover {
    color: var(--primary-color);
}

.nav-link::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 2px;
    background: var(--primary-color);
    transition: var(--transition);
}

.nav-link:hover::after,
.nav-link.active::after {
    width: 100%;
}

.nav-link.active {
    color: var(--primary-color);
}

.mobile-menu-toggle {
    display: none;
    flex-direction: column;
    gap: 4px;
    background: none;
    border: none;
    cursor: pointer;
    padding: var(--spacing-xs);
}

.mobile-menu-toggle span {
    width: 25px;
    height: 3px;
    background: var(--text-primary);
    transition: var(--transition);
    border-radius: 2px;
}

/* Hero Section */
.hero-section {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 80px;
    background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--bg-primary) 100%);
}

.hero-content {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: var(--spacing-2xl);
    align-items: center;
}

.profile-image-wrapper {
    position: relative;
    width: 300px;
    height: 300px;
    margin: 0 auto;
    transition: var(--transition);
    display: flex;
    align-items: center;
    justify-content: center;
}

.profile-image-wrapper::before {
    content: '';
    position: absolute;
    top: -10px;
    left: -10px;
    right: -10px;
    bottom: -10px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--primary-color), var(--accent-color));
    opacity: 0;
    transition: var(--transition);
    z-index: -1;
}

.profile-image-wrapper:hover::before {
    opacity: 0.2;
}

.profile-image-wrapper:hover {
    transform: scale(1.05);
}

.profile-photo {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center center;
    border-radius: 50%;
    border: 5px solid var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.3);
    display: none;
    transition: var(--transition);
    background: var(--bg-primary);
    margin: 0 auto;
}

.profile-photo:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.4);
    border-color: var(--accent-color);
}

.profile-placeholder {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--bg-secondary), var(--bg-primary));
    border: 5px solid var(--primary-color);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 120px;
    color: var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.2);
    transition: var(--transition);
}

.profile-placeholder:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.3);
    transform: scale(1.05);
}

.profile-photo:not([src=""]) {
    display: block;
}

.profile-photo:not([src=""]) ~ .profile-placeholder {
    display: none;
}

/* Ensure image loads properly */
.profile-photo[src*="profile-photo"] {
    display: block;
}

.profile-photo[src*="profile-photo"] ~ .profile-placeholder {
    display: none;
}

.hero-text h1 {
    font-size: var(--font-size-3xl);
    margin-bottom: var(--spacing-sm);
}

.hero-subtitle {
    font-size: var(--font-size-lg);
    color: var(--primary-color);
    font-weight: 600;
    margin-bottom: var(--spacing-md);
}

.hero-description {
    font-size: var(--font-size-base);
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-lg);
}

.hero-buttons {
    display: flex;
    gap: var(--spacing-md);
    flex-wrap: wrap;
}

/* About Section */
.about-section {
    background: var(--bg-primary);
}

.about-content {
    max-width: 800px;
    margin: 0 auto;
}

.about-text h3 {
    color: var(--primary-color);
    margin-top: var(--spacing-lg);
    margin-bottom: var(--spacing-sm);
}

.about-text p {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.qualifications-list,
.activities-list {
    list-style: none;
    padding: 0;
    margin: var(--spacing-md) 0;
}

.qualifications-list li,
.activities-list li {
    padding: var(--spacing-sm) 0;
    color: var(--text-secondary);
    display: flex;
    align-items: flex-start;
    gap: var(--spacing-sm);
}

.qualifications-list li i,
.activities-list li i {
    color: var(--primary-color);
    margin-top: 4px;
    flex-shrink: 0;
}

/* Projects Section */
.projects-section {
    background: var(--bg-secondary);
}

.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: var(--spacing-xl);
}

.project-card {
    overflow: hidden;
}

.project-image-wrapper {
    width: 100%;
    height: 250px;
    overflow: hidden;
    position: relative;
    background: var(--bg-secondary);
    margin-bottom: var(--spacing-md);
}

.project-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: var(--transition);
    display: none;
}

.project-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 60px;
    color: var(--text-secondary);
    background: var(--bg-secondary);
}

.project-image:not([src=""]) {
    display: block;
}

.project-image:not([src=""]) ~ .project-placeholder {
    display: none;
}

.project-card:hover .project-image {
    transform: scale(1.1);
}

.project-content h3 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
}

.project-description {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.project-tech {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
    margin-bottom: var(--spacing-md);
}

.tech-tag {
    padding: var(--spacing-xs) var(--spacing-sm);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-size: var(--font-size-sm);
    font-weight: 600;
}

.project-links {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
}

.project-links .btn {
    flex: 1;
    min-width: 120px;
}

.project-links .btn i {
    margin-right: var(--spacing-xs);
}

/* Resume Section */
.resume-section {
    background: var(--bg-primary);
}

.resume-content {
    max-width: 900px;
    margin: 0 auto;
}

.resume-card {
    text-align: center;
    margin-bottom: var(--spacing-xl);
}

.resume-preview {
    margin-top: var(--spacing-xl);
}

.resume-details {
    display: grid;
    gap: var(--spacing-lg);
}

.resume-item h4 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
    display: flex;
    align-items: center;
    gap: var(--spacing-sm);
}

.resume-item h4 i {
    font-size: var(--font-size-lg);
}

.resume-item ul {
    list-style: none;
    padding-left: 0;
}

.resume-item ul li {
    padding: var(--spacing-xs) 0;
    color: var(--text-secondary);
    padding-left: var(--spacing-md);
    position: relative;
}

.resume-item ul li::before {
    content: '▸';
    position: absolute;
    left: 0;
    color: var(--primary-color);
}

.skills-grid {
    display: flex;
    flex-wrap: wrap;
    gap: var(--spacing-sm);
}

.skill-item {
    padding: var(--spacing-xs) var(--spacing-md);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-weight: 600;
    font-size: var(--font-size-sm);
}

/* Footer */
.footer {
    background-color: var(--bg-dark);
    color: white;
    padding: var(--spacing-xl) 0;
    text-align: center;
}

.footer-content {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-md);
    align-items: center;
}

.footer-text p {
    margin: var(--spacing-xs) 0;
    color: rgba(255, 255, 255, 0.8);
}

.footer-note {
    font-size: var(--font-size-sm);
}

.social-links {
    display: flex;
    gap: var(--spacing-lg);
    margin: var(--spacing-md) 0;
}

.social-link {
    width: 50px;
    height: 50px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.1);
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: var(--font-size-xl);
    transition: var(--transition);
}

.social-link:hover {
    background: var(--primary-color);
    transform: translateY(-3px);
    box-shadow: 0 4px 15px rgba(0, 123, 255, 0.4);
}

.repository-link {
    margin-top: var(--spacing-md);
}

.repo-link {
    color: white;
    display: inline-flex;
    align-items: center;
    gap: var(--spacing-sm);
    padding: var(--spacing-sm) var(--spacing-lg);
    background: rgba(255, 255, 255, 0.1);
    border-radius: var(--border-radius);
    transition: var(--transition);
}

.repo-link:hover {
    background: rgba(255, 255, 255, 0.2);
    transform: translateY(-2px);
}

.repo-link i {
    font-size: var(--font-size-lg);
}

/* Fade-in Animation */
.fade-in {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
}

.fade-in.visible {
    opacity: 1;
    transform: translateY(0);
}


```


Checking responsive styles to ensure the image stays centered on all screen sizes:


```css
/* Component Styles - Reusable UI components */

/* Buttons */
.btn {
    display: inline-block;
    padding: var(--spacing-sm) var(--spacing-lg);
    border-radius: var(--border-radius);
    font-weight: 600;
    transition: var(--transition);
    text-align: center;
    cursor: pointer;
}

.btn-primary {
    background-color: var(--primary-color);
    color: white;
}

.btn-primary:hover {
    background-color: #0056b3;
    transform: translateY(-2px);
    box-shadow: var(--box-shadow);
}

.btn-secondary {
    background-color: var(--secondary-color);
    color: white;
}

.btn-outline {
    border: 2px solid var(--primary-color);
    color: var(--primary-color);
    background: transparent;
}

.btn-outline:hover {
    background-color: var(--primary-color);
    color: white;
}

/* Cards */
.card {
    background: var(--bg-primary);
    border-radius: var(--border-radius);
    box-shadow: var(--box-shadow);
    padding: var(--spacing-lg);
    transition: var(--transition);
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

/* Navigation */
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: var(--bg-primary);
    box-shadow: var(--box-shadow);
    z-index: 1000;
    transition: var(--transition);
    padding: var(--spacing-sm) 0;
}

.navbar.scrolled {
    box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
    padding: var(--spacing-xs) 0;
}

.nav-wrapper {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: var(--font-size-xl);
    font-weight: 700;
    color: var(--primary-color);
}

.nav-menu {
    display: flex;
    gap: var(--spacing-lg);
    align-items: center;
}

.nav-link {
    color: var(--text-primary);
    font-weight: 500;
    transition: var(--transition);
    position: relative;
    padding: var(--spacing-xs) 0;
}

.nav-link:hover {
    color: var(--primary-color);
}

.nav-link::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 2px;
    background: var(--primary-color);
    transition: var(--transition);
}

.nav-link:hover::after,
.nav-link.active::after {
    width: 100%;
}

.nav-link.active {
    color: var(--primary-color);
}

.mobile-menu-toggle {
    display: none;
    flex-direction: column;
    gap: 4px;
    background: none;
    border: none;
    cursor: pointer;
    padding: var(--spacing-xs);
}

.mobile-menu-toggle span {
    width: 25px;
    height: 3px;
    background: var(--text-primary);
    transition: var(--transition);
    border-radius: 2px;
}

/* Hero Section */
.hero-section {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 80px;
    background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--bg-primary) 100%);
}

.hero-content {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: var(--spacing-2xl);
    align-items: center;
    justify-items: center;
}

.profile-image-wrapper {
    position: relative;
    width: 300px;
    height: 300px;
    margin: 0 auto;
    transition: var(--transition);
    display: flex;
    align-items: center;
    justify-content: center;
}

.profile-image-wrapper::before {
    content: '';
    position: absolute;
    top: -10px;
    left: -10px;
    right: -10px;
    bottom: -10px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--primary-color), var(--accent-color));
    opacity: 0;
    transition: var(--transition);
    z-index: -1;
}

.profile-image-wrapper:hover::before {
    opacity: 0.2;
}

.profile-image-wrapper:hover {
    transform: scale(1.05);
}

.profile-photo {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center center;
    border-radius: 50%;
    border: 5px solid var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.3);
    display: none;
    transition: var(--transition);
    background: var(--bg-primary);
    margin: 0 auto;
}

.profile-photo:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.4);
    border-color: var(--accent-color);
}

.profile-placeholder {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--bg-secondary), var(--bg-primary));
    border: 5px solid var(--primary-color);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 120px;
    color: var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.2);
    transition: var(--transition);
}

.profile-placeholder:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.3);
    transform: scale(1.05);
}

.profile-photo:not([src=""]) {
    display: block;
}

.profile-photo:not([src=""]) ~ .profile-placeholder {
    display: none;
}

/* Ensure image loads properly */
.profile-photo[src*="profile-photo"] {
    display: block;
}

.profile-photo[src*="profile-photo"] ~ .profile-placeholder {
    display: none;
}

.hero-text h1 {
    font-size: var(--font-size-3xl);
    margin-bottom: var(--spacing-sm);
}

.hero-subtitle {
    font-size: var(--font-size-lg);
    color: var(--primary-color);
    font-weight: 600;
    margin-bottom: var(--spacing-md);
}

.hero-description {
    font-size: var(--font-size-base);
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-lg);
}

.hero-buttons {
    display: flex;
    gap: var(--spacing-md);
    flex-wrap: wrap;
}

/* About Section */
.about-section {
    background: var(--bg-primary);
}

.about-content {
    max-width: 800px;
    margin: 0 auto;
}

.about-text h3 {
    color: var(--primary-color);
    margin-top: var(--spacing-lg);
    margin-bottom: var(--spacing-sm);
}

.about-text p {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.qualifications-list,
.activities-list {
    list-style: none;
    padding: 0;
    margin: var(--spacing-md) 0;
}

.qualifications-list li,
.activities-list li {
    padding: var(--spacing-sm) 0;
    color: var(--text-secondary);
    display: flex;
    align-items: flex-start;
    gap: var(--spacing-sm);
}

.qualifications-list li i,
.activities-list li i {
    color: var(--primary-color);
    margin-top: 4px;
    flex-shrink: 0;
}

/* Projects Section */
.projects-section {
    background: var(--bg-secondary);
}

.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: var(--spacing-xl);
}

.project-card {
    overflow: hidden;
}

.project-image-wrapper {
    width: 100%;
    height: 250px;
    overflow: hidden;
    position: relative;
    background: var(--bg-secondary);
    margin-bottom: var(--spacing-md);
}

.project-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: var(--transition);
    display: none;
}

.project-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 60px;
    color: var(--text-secondary);
    background: var(--bg-secondary);
}

.project-image:not([src=""]) {
    display: block;
}

.project-image:not([src=""]) ~ .project-placeholder {
    display: none;
}

.project-card:hover .project-image {
    transform: scale(1.1);
}

.project-content h3 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
}

.project-description {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.project-tech {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
    margin-bottom: var(--spacing-md);
}

.tech-tag {
    padding: var(--spacing-xs) var(--spacing-sm);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-size: var(--font-size-sm);
    font-weight: 600;
}

.project-links {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
}

.project-links .btn {
    flex: 1;
    min-width: 120px;
}

.project-links .btn i {
    margin-right: var(--spacing-xs);
}

/* Resume Section */
.resume-section {
    background: var(--bg-primary);
}

.resume-content {
    max-width: 900px;
    margin: 0 auto;
}

.resume-card {
    text-align: center;
    margin-bottom: var(--spacing-xl);
}

.resume-preview {
    margin-top: var(--spacing-xl);
}

.resume-details {
    display: grid;
    gap: var(--spacing-lg);
}

.resume-item h4 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
    display: flex;
    align-items: center;
    gap: var(--spacing-sm);
}

.resume-item h4 i {
    font-size: var(--font-size-lg);
}

.resume-item ul {
    list-style: none;
    padding-left: 0;
}

.resume-item ul li {
    padding: var(--spacing-xs) 0;
    color: var(--text-secondary);
    padding-left: var(--spacing-md);
    position: relative;
}

.resume-item ul li::before {
    content: '▸';
    position: absolute;
    left: 0;
    color: var(--primary-color);
}

.skills-grid {
    display: flex;
    flex-wrap: wrap;
    gap: var(--spacing-sm);
}

.skill-item {
    padding: var(--spacing-xs) var(--spacing-md);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-weight: 600;
    font-size: var(--font-size-sm);
}

/* Footer */
.footer {
    background-color: var(--bg-dark);
    color: white;
    padding: var(--spacing-xl) 0;
    text-align: center;
}

.footer-content {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-md);
    align-items: center;
}

.footer-text p {
    margin: var(--spacing-xs) 0;
    color: rgba(255, 255, 255, 0.8);
}

.footer-note {
    font-size: var(--font-size-sm);
}

.social-links {
    display: flex;
    gap: var(--spacing-lg);
    margin: var(--spacing-md) 0;
}

.social-link {
    width: 50px;
    height: 50px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.1);
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: var(--font-size-xl);
    transition: var(--transition);
}

.social-link:hover {
    background: var(--primary-color);
    transform: translateY(-3px);
    box-shadow: 0 4px 15px rgba(0, 123, 255, 0.4);
}

.repository-link {
    margin-top: var(--spacing-md);
}

.repo-link {
    color: white;
    display: inline-flex;
    align-items: center;
    gap: var(--spacing-sm);
    padding: var(--spacing-sm) var(--spacing-lg);
    background: rgba(255, 255, 255, 0.1);
    border-radius: var(--border-radius);
    transition: var(--transition);
}

.repo-link:hover {
    background: rgba(255, 255, 255, 0.2);
    transform: translateY(-2px);
}

.repo-link i {
    font-size: var(--font-size-lg);
}

/* Fade-in Animation */
.fade-in {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
}

.fade-in.visible {
    opacity: 1;
    transform: translateY(0);
}


```


Updating responsive styles to maintain centering on mobile and ensuring the image displays correctly:


```css
/* Responsive Styles - Media queries for different screen sizes */

/* Tablet */
@media (max-width: 992px) {
    .grid-3 {
        grid-template-columns: repeat(2, 1fr);
    }
    
    .grid-4 {
        grid-template-columns: repeat(2, 1fr);
    }
    
    h1 {
        font-size: var(--font-size-2xl);
    }
    
    h2 {
        font-size: var(--font-size-xl);
    }
    
    .hero-content {
        grid-template-columns: 1fr;
        text-align: center;
    }
    
    .profile-image-wrapper {
        width: 250px;
        height: 250px;
    }
    
    .projects-grid {
        grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    }
}

/* Mobile */
@media (max-width: 768px) {
    .grid-2,
    .grid-3,
    .grid-4 {
        grid-template-columns: 1fr;
    }
    
    section {
        padding: var(--spacing-xl) 0;
    }
    
    .container {
        padding: 0 var(--spacing-sm);
    }
    
    h1 {
        font-size: var(--font-size-xl);
    }
    
    h2 {
        font-size: var(--font-size-lg);
    }
    
    /* Mobile Navigation */
    .mobile-menu-toggle {
        display: flex;
    }
    
    .nav-menu {
        position: fixed;
        top: 60px;
        left: -100%;
        width: 100%;
        height: calc(100vh - 60px);
        background: var(--bg-primary);
        flex-direction: column;
        justify-content: flex-start;
        align-items: center;
        padding-top: var(--spacing-xl);
        transition: left 0.3s ease;
        box-shadow: var(--box-shadow);
    }
    
    .nav-menu.active {
        left: 0;
    }
    
    .nav-menu li {
        width: 100%;
        text-align: center;
    }
    
    .nav-link {
        display: block;
        padding: var(--spacing-md);
        width: 100%;
    }
    
    /* Hero Section Mobile */
    .hero-section {
        padding-top: 100px;
        min-height: auto;
    }
    
    .hero-content {
        grid-template-columns: 1fr;
        gap: var(--spacing-lg);
        justify-items: center;
        text-align: center;
    }
    
    .profile-image-wrapper {
        width: 200px;
        height: 200px;
        margin: 0 auto;
    }
    
    .profile-placeholder {
        font-size: 80px;
    }
    
    .hero-buttons {
        justify-content: center;
    }
    
    .hero-buttons .btn {
        flex: 1;
        min-width: 140px;
    }
    
    /* Projects Mobile */
    .projects-grid {
        grid-template-columns: 1fr;
    }
    
    .project-links {
        flex-direction: column;
    }
    
    .project-links .btn {
        width: 100%;
    }
    
    /* Resume Mobile */
    .resume-details {
        grid-template-columns: 1fr;
    }
    
    /* Footer Mobile */
    .social-links {
        flex-wrap: wrap;
        justify-content: center;
    }
    
    .footer-content {
        padding: 0 var(--spacing-sm);
    }
}

/* Small Mobile */
@media (max-width: 576px) {
    :root {
        --font-size-3xl: 36px;
        --font-size-2xl: 28px;
    }
    
    .hero-section {
        padding-top: 80px;
    }
    
    .profile-image-wrapper {
        width: 180px;
        height: 180px;
    }
    
    .profile-placeholder {
        font-size: 60px;
    }
    
    .hero-text h1 {
        font-size: var(--font-size-xl);
    }
    
    .hero-subtitle {
        font-size: var(--font-size-base);
    }
    
    .hero-description {
        font-size: var(--font-size-sm);
    }
    
    .section-title {
        font-size: var(--font-size-xl);
    }
    
    .project-image-wrapper {
        height: 200px;
    }
    
    .social-link {
        width: 45px;
        height: 45px;
        font-size: var(--font-size-lg);
    }
}


```


Updating the CSS to ensure the image displays correctly and is centered:


```css
/* Component Styles - Reusable UI components */

/* Buttons */
.btn {
    display: inline-block;
    padding: var(--spacing-sm) var(--spacing-lg);
    border-radius: var(--border-radius);
    font-weight: 600;
    transition: var(--transition);
    text-align: center;
    cursor: pointer;
}

.btn-primary {
    background-color: var(--primary-color);
    color: white;
}

.btn-primary:hover {
    background-color: #0056b3;
    transform: translateY(-2px);
    box-shadow: var(--box-shadow);
}

.btn-secondary {
    background-color: var(--secondary-color);
    color: white;
}

.btn-outline {
    border: 2px solid var(--primary-color);
    color: var(--primary-color);
    background: transparent;
}

.btn-outline:hover {
    background-color: var(--primary-color);
    color: white;
}

/* Cards */
.card {
    background: var(--bg-primary);
    border-radius: var(--border-radius);
    box-shadow: var(--box-shadow);
    padding: var(--spacing-lg);
    transition: var(--transition);
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

/* Navigation */
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: var(--bg-primary);
    box-shadow: var(--box-shadow);
    z-index: 1000;
    transition: var(--transition);
    padding: var(--spacing-sm) 0;
}

.navbar.scrolled {
    box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
    padding: var(--spacing-xs) 0;
}

.nav-wrapper {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: var(--font-size-xl);
    font-weight: 700;
    color: var(--primary-color);
}

.nav-menu {
    display: flex;
    gap: var(--spacing-lg);
    align-items: center;
}

.nav-link {
    color: var(--text-primary);
    font-weight: 500;
    transition: var(--transition);
    position: relative;
    padding: var(--spacing-xs) 0;
}

.nav-link:hover {
    color: var(--primary-color);
}

.nav-link::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 2px;
    background: var(--primary-color);
    transition: var(--transition);
}

.nav-link:hover::after,
.nav-link.active::after {
    width: 100%;
}

.nav-link.active {
    color: var(--primary-color);
}

.mobile-menu-toggle {
    display: none;
    flex-direction: column;
    gap: 4px;
    background: none;
    border: none;
    cursor: pointer;
    padding: var(--spacing-xs);
}

.mobile-menu-toggle span {
    width: 25px;
    height: 3px;
    background: var(--text-primary);
    transition: var(--transition);
    border-radius: 2px;
}

/* Hero Section */
.hero-section {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 80px;
    background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--bg-primary) 100%);
}

.hero-content {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: var(--spacing-2xl);
    align-items: center;
    justify-items: center;
}

.profile-image-wrapper {
    position: relative;
    width: 300px;
    height: 300px;
    margin: 0 auto;
    transition: var(--transition);
    display: flex;
    align-items: center;
    justify-content: center;
}

.profile-image-wrapper::before {
    content: '';
    position: absolute;
    top: -10px;
    left: -10px;
    right: -10px;
    bottom: -10px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--primary-color), var(--accent-color));
    opacity: 0;
    transition: var(--transition);
    z-index: -1;
}

.profile-image-wrapper:hover::before {
    opacity: 0.2;
}

.profile-image-wrapper:hover {
    transform: scale(1.05);
}

.profile-photo {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center center;
    border-radius: 50%;
    border: 5px solid var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.3);
    display: none;
    transition: var(--transition);
    background: var(--bg-primary);
    margin: 0 auto;
}

.profile-photo:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.4);
    border-color: var(--accent-color);
}

.profile-placeholder {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--bg-secondary), var(--bg-primary));
    border: 5px solid var(--primary-color);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 120px;
    color: var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.2);
    transition: var(--transition);
}

.profile-placeholder:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.3);
    transform: scale(1.05);
}

.profile-photo:not([src=""]) {
    display: block;
}

.profile-photo:not([src=""]) ~ .profile-placeholder {
    display: none;
}

/* Ensure image loads properly */
.profile-photo[src*="profile-photo"] {
    display: block;
}

.profile-photo[src*="profile-photo"] ~ .profile-placeholder {
    display: none;
}

/* Force display when image has valid src */
.profile-photo[src]:not([src=""]) {
    display: block !important;
}

.profile-photo[src]:not([src=""]) ~ .profile-placeholder {
    display: none !important;
}

.hero-text h1 {
    font-size: var(--font-size-3xl);
    margin-bottom: var(--spacing-sm);
}

.hero-subtitle {
    font-size: var(--font-size-lg);
    color: var(--primary-color);
    font-weight: 600;
    margin-bottom: var(--spacing-md);
}

.hero-description {
    font-size: var(--font-size-base);
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-lg);
}

.hero-buttons {
    display: flex;
    gap: var(--spacing-md);
    flex-wrap: wrap;
}

/* About Section */
.about-section {
    background: var(--bg-primary);
}

.about-content {
    max-width: 800px;
    margin: 0 auto;
}

.about-text h3 {
    color: var(--primary-color);
    margin-top: var(--spacing-lg);
    margin-bottom: var(--spacing-sm);
}

.about-text p {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.qualifications-list,
.activities-list {
    list-style: none;
    padding: 0;
    margin: var(--spacing-md) 0;
}

.qualifications-list li,
.activities-list li {
    padding: var(--spacing-sm) 0;
    color: var(--text-secondary);
    display: flex;
    align-items: flex-start;
    gap: var(--spacing-sm);
}

.qualifications-list li i,
.activities-list li i {
    color: var(--primary-color);
    margin-top: 4px;
    flex-shrink: 0;
}

/* Projects Section */
.projects-section {
    background: var(--bg-secondary);
}

.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: var(--spacing-xl);
}

.project-card {
    overflow: hidden;
}

.project-image-wrapper {
    width: 100%;
    height: 250px;
    overflow: hidden;
    position: relative;
    background: var(--bg-secondary);
    margin-bottom: var(--spacing-md);
}

.project-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: var(--transition);
    display: none;
}

.project-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 60px;
    color: var(--text-secondary);
    background: var(--bg-secondary);
}

.project-image:not([src=""]) {
    display: block;
}

.project-image:not([src=""]) ~ .project-placeholder {
    display: none;
}

.project-card:hover .project-image {
    transform: scale(1.1);
}

.project-content h3 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
}

.project-description {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.project-tech {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
    margin-bottom: var(--spacing-md);
}

.tech-tag {
    padding: var(--spacing-xs) var(--spacing-sm);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-size: var(--font-size-sm);
    font-weight: 600;
}

.project-links {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
}

.project-links .btn {
    flex: 1;
    min-width: 120px;
}

.project-links .btn i {
    margin-right: var(--spacing-xs);
}

/* Resume Section */
.resume-section {
    background: var(--bg-primary);
}

.resume-content {
    max-width: 900px;
    margin: 0 auto;
}

.resume-card {
    text-align: center;
    margin-bottom: var(--spacing-xl);
}

.resume-preview {
    margin-top: var(--spacing-xl);
}

.resume-details {
    display: grid;
    gap: var(--spacing-lg);
}

.resume-item h4 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
    display: flex;
    align-items: center;
    gap: var(--spacing-sm);
}

.resume-item h4 i {
    font-size: var(--font-size-lg);
}

.resume-item ul {
    list-style: none;
    padding-left: 0;
}

.resume-item ul li {
    padding: var(--spacing-xs) 0;
    color: var(--text-secondary);
    padding-left: var(--spacing-md);
    position: relative;
}

.resume-item ul li::before {
    content: '▸';
    position: absolute;
    left: 0;
    color: var(--primary-color);
}

.skills-grid {
    display: flex;
    flex-wrap: wrap;
    gap: var(--spacing-sm);
}

.skill-item {
    padding: var(--spacing-xs) var(--spacing-md);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-weight: 600;
    font-size: var(--font-size-sm);
}

/* Footer */
.footer {
    background-color: var(--bg-dark);
    color: white;
    padding: var(--spacing-xl) 0;
    text-align: center;
}

.footer-content {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-md);
    align-items: center;
}

.footer-text p {
    margin: var(--spacing-xs) 0;
    color: rgba(255, 255, 255, 0.8);
}

.footer-note {
    font-size: var(--font-size-sm);
}

.social-links {
    display: flex;
    gap: var(--spacing-lg);
    margin: var(--spacing-md) 0;
}

.social-link {
    width: 50px;
    height: 50px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.1);
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: var(--font-size-xl);
    transition: var(--transition);
}

.social-link:hover {
    background: var(--primary-color);
    transform: translateY(-3px);
    box-shadow: 0 4px 15px rgba(0, 123, 255, 0.4);
}

.repository-link {
    margin-top: var(--spacing-md);
}

.repo-link {
    color: white;
    display: inline-flex;
    align-items: center;
    gap: var(--spacing-sm);
    padding: var(--spacing-sm) var(--spacing-lg);
    background: rgba(255, 255, 255, 0.1);
    border-radius: var(--border-radius);
    transition: var(--transition);
}

.repo-link:hover {
    background: rgba(255, 255, 255, 0.2);
    transform: translateY(-2px);
}

.repo-link i {
    font-size: var(--font-size-lg);
}

/* Fade-in Animation */
.fade-in {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
}

.fade-in.visible {
    opacity: 1;
    transform: translateY(0);
}


```


Centered the profile photo. Updates:

## Centering improvements

1. **Profile image wrapper**:
   - Added `display: flex` with `align-items: center` and `justify-content: center`
   - Kept `margin: 0 auto` for horizontal centering

2. **Profile photo**:
   - Added `object-position: center center` to center the image content
   - Added `margin: 0 auto` for additional centering

3. **Hero content grid**:
   - Added `justify-items: center` to center grid items

4. **Mobile responsive**:
   - Ensured centering on mobile with `margin: 0 auto` and `text-align: center`
   - Maintained centering across screen sizes

The profile photo is now centered horizontally and vertically within its container, and the image content is centered. The HTML already references `profile-photo.jpeg`, so your image should display correctly.

Refresh your browser to see the centered profile photo.

---

**User**

add defoult images for projects

---

**Cursor**


Adding default images for the projects section. Checking the current structure and updating it:



Creating default project images using CSS gradients and icons, so projects look good even without screenshots:


```css
/* Component Styles - Reusable UI components */

/* Buttons */
.btn {
    display: inline-block;
    padding: var(--spacing-sm) var(--spacing-lg);
    border-radius: var(--border-radius);
    font-weight: 600;
    transition: var(--transition);
    text-align: center;
    cursor: pointer;
}

.btn-primary {
    background-color: var(--primary-color);
    color: white;
}

.btn-primary:hover {
    background-color: #0056b3;
    transform: translateY(-2px);
    box-shadow: var(--box-shadow);
}

.btn-secondary {
    background-color: var(--secondary-color);
    color: white;
}

.btn-outline {
    border: 2px solid var(--primary-color);
    color: var(--primary-color);
    background: transparent;
}

.btn-outline:hover {
    background-color: var(--primary-color);
    color: white;
}

/* Cards */
.card {
    background: var(--bg-primary);
    border-radius: var(--border-radius);
    box-shadow: var(--box-shadow);
    padding: var(--spacing-lg);
    transition: var(--transition);
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

/* Navigation */
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: var(--bg-primary);
    box-shadow: var(--box-shadow);
    z-index: 1000;
    transition: var(--transition);
    padding: var(--spacing-sm) 0;
}

.navbar.scrolled {
    box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
    padding: var(--spacing-xs) 0;
}

.nav-wrapper {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: var(--font-size-xl);
    font-weight: 700;
    color: var(--primary-color);
}

.nav-menu {
    display: flex;
    gap: var(--spacing-lg);
    align-items: center;
}

.nav-link {
    color: var(--text-primary);
    font-weight: 500;
    transition: var(--transition);
    position: relative;
    padding: var(--spacing-xs) 0;
}

.nav-link:hover {
    color: var(--primary-color);
}

.nav-link::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 2px;
    background: var(--primary-color);
    transition: var(--transition);
}

.nav-link:hover::after,
.nav-link.active::after {
    width: 100%;
}

.nav-link.active {
    color: var(--primary-color);
}

.mobile-menu-toggle {
    display: none;
    flex-direction: column;
    gap: 4px;
    background: none;
    border: none;
    cursor: pointer;
    padding: var(--spacing-xs);
}

.mobile-menu-toggle span {
    width: 25px;
    height: 3px;
    background: var(--text-primary);
    transition: var(--transition);
    border-radius: 2px;
}

/* Hero Section */
.hero-section {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 80px;
    background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--bg-primary) 100%);
}

.hero-content {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: var(--spacing-2xl);
    align-items: center;
    justify-items: center;
}

.profile-image-wrapper {
    position: relative;
    width: 300px;
    height: 300px;
    margin: 0 auto;
    transition: var(--transition);
    display: flex;
    align-items: center;
    justify-content: center;
}

.profile-image-wrapper::before {
    content: '';
    position: absolute;
    top: -10px;
    left: -10px;
    right: -10px;
    bottom: -10px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--primary-color), var(--accent-color));
    opacity: 0;
    transition: var(--transition);
    z-index: -1;
}

.profile-image-wrapper:hover::before {
    opacity: 0.2;
}

.profile-image-wrapper:hover {
    transform: scale(1.05);
}

.profile-photo {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center center;
    border-radius: 50%;
    border: 5px solid var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.3);
    display: none;
    transition: var(--transition);
    background: var(--bg-primary);
    margin: 0 auto;
}

.profile-photo:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.4);
    border-color: var(--accent-color);
}

.profile-placeholder {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--bg-secondary), var(--bg-primary));
    border: 5px solid var(--primary-color);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 120px;
    color: var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.2);
    transition: var(--transition);
}

.profile-placeholder:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.3);
    transform: scale(1.05);
}

.profile-photo:not([src=""]) {
    display: block;
}

.profile-photo:not([src=""]) ~ .profile-placeholder {
    display: none;
}

/* Ensure image loads properly */
.profile-photo[src*="profile-photo"] {
    display: block;
}

.profile-photo[src*="profile-photo"] ~ .profile-placeholder {
    display: none;
}

/* Force display when image has valid src */
.profile-photo[src]:not([src=""]) {
    display: block !important;
}

.profile-photo[src]:not([src=""]) ~ .profile-placeholder {
    display: none !important;
}

.hero-text h1 {
    font-size: var(--font-size-3xl);
    margin-bottom: var(--spacing-sm);
}

.hero-subtitle {
    font-size: var(--font-size-lg);
    color: var(--primary-color);
    font-weight: 600;
    margin-bottom: var(--spacing-md);
}

.hero-description {
    font-size: var(--font-size-base);
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-lg);
}

.hero-buttons {
    display: flex;
    gap: var(--spacing-md);
    flex-wrap: wrap;
}

/* About Section */
.about-section {
    background: var(--bg-primary);
}

.about-content {
    max-width: 800px;
    margin: 0 auto;
}

.about-text h3 {
    color: var(--primary-color);
    margin-top: var(--spacing-lg);
    margin-bottom: var(--spacing-sm);
}

.about-text p {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.qualifications-list,
.activities-list {
    list-style: none;
    padding: 0;
    margin: var(--spacing-md) 0;
}

.qualifications-list li,
.activities-list li {
    padding: var(--spacing-sm) 0;
    color: var(--text-secondary);
    display: flex;
    align-items: flex-start;
    gap: var(--spacing-sm);
}

.qualifications-list li i,
.activities-list li i {
    color: var(--primary-color);
    margin-top: 4px;
    flex-shrink: 0;
}

/* Projects Section */
.projects-section {
    background: var(--bg-secondary);
}

.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: var(--spacing-xl);
}

.project-card {
    overflow: hidden;
}

.project-image-wrapper {
    width: 100%;
    height: 250px;
    overflow: hidden;
    position: relative;
    background: var(--bg-secondary);
    margin-bottom: var(--spacing-md);
}

.project-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: var(--transition);
    display: none;
}

.project-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    font-size: 60px;
    color: white;
    background: linear-gradient(135deg, var(--primary-color) 0%, var(--accent-color) 100%);
    position: relative;
    overflow: hidden;
}

.project-placeholder::before {
    content: '';
    position: absolute;
    top: -50%;
    left: -50%;
    width: 200%;
    height: 200%;
    background: repeating-linear-gradient(
        45deg,
        transparent,
        transparent 10px,
        rgba(255, 255, 255, 0.05) 10px,
        rgba(255, 255, 255, 0.05) 20px
    );
    animation: slide 20s linear infinite;
}

@keyframes slide {
    0% {
        transform: translate(0, 0);
    }
    100% {
        transform: translate(50px, 50px);
    }
}

.project-placeholder i {
    position: relative;
    z-index: 1;
    opacity: 0.9;
}

/* Specific styling for each project placeholder */
#project1Placeholder {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

#project2Placeholder {
    background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
}

.project-image:not([src=""]) {
    display: block;
}

.project-image:not([src=""]) ~ .project-placeholder {
    display: none;
}

.project-card:hover .project-image {
    transform: scale(1.1);
}

.project-content h3 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
}

.project-description {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.project-tech {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
    margin-bottom: var(--spacing-md);
}

.tech-tag {
    padding: var(--spacing-xs) var(--spacing-sm);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-size: var(--font-size-sm);
    font-weight: 600;
}

.project-links {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
}

.project-links .btn {
    flex: 1;
    min-width: 120px;
}

.project-links .btn i {
    margin-right: var(--spacing-xs);
}

/* Resume Section */
.resume-section {
    background: var(--bg-primary);
}

.resume-content {
    max-width: 900px;
    margin: 0 auto;
}

.resume-card {
    text-align: center;
    margin-bottom: var(--spacing-xl);
}

.resume-preview {
    margin-top: var(--spacing-xl);
}

.resume-details {
    display: grid;
    gap: var(--spacing-lg);
}

.resume-item h4 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
    display: flex;
    align-items: center;
    gap: var(--spacing-sm);
}

.resume-item h4 i {
    font-size: var(--font-size-lg);
}

.resume-item ul {
    list-style: none;
    padding-left: 0;
}

.resume-item ul li {
    padding: var(--spacing-xs) 0;
    color: var(--text-secondary);
    padding-left: var(--spacing-md);
    position: relative;
}

.resume-item ul li::before {
    content: '▸';
    position: absolute;
    left: 0;
    color: var(--primary-color);
}

.skills-grid {
    display: flex;
    flex-wrap: wrap;
    gap: var(--spacing-sm);
}

.skill-item {
    padding: var(--spacing-xs) var(--spacing-md);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-weight: 600;
    font-size: var(--font-size-sm);
}

/* Footer */
.footer {
    background-color: var(--bg-dark);
    color: white;
    padding: var(--spacing-xl) 0;
    text-align: center;
}

.footer-content {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-md);
    align-items: center;
}

.footer-text p {
    margin: var(--spacing-xs) 0;
    color: rgba(255, 255, 255, 0.8);
}

.footer-note {
    font-size: var(--font-size-sm);
}

.social-links {
    display: flex;
    gap: var(--spacing-lg);
    margin: var(--spacing-md) 0;
}

.social-link {
    width: 50px;
    height: 50px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.1);
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: var(--font-size-xl);
    transition: var(--transition);
}

.social-link:hover {
    background: var(--primary-color);
    transform: translateY(-3px);
    box-shadow: 0 4px 15px rgba(0, 123, 255, 0.4);
}

.repository-link {
    margin-top: var(--spacing-md);
}

.repo-link {
    color: white;
    display: inline-flex;
    align-items: center;
    gap: var(--spacing-sm);
    padding: var(--spacing-sm) var(--spacing-lg);
    background: rgba(255, 255, 255, 0.1);
    border-radius: var(--border-radius);
    transition: var(--transition);
}

.repo-link:hover {
    background: rgba(255, 255, 255, 0.2);
    transform: translateY(-2px);
}

.repo-link i {
    font-size: var(--font-size-lg);
}

/* Fade-in Animation */
.fade-in {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
}

.fade-in.visible {
    opacity: 1;
    transform: translateY(0);
}


```

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Personal Portfolio Website">
    <title>Your Name - Portfolio</title>
    
    <!-- CSS Files -->
    <link rel="stylesheet" href="css/reset.css">
    <link rel="stylesheet" href="css/variables.css">
    <link rel="stylesheet" href="css/base.css">
    <link rel="stylesheet" href="css/components.css">
    <link rel="stylesheet" href="css/layout.css">
    <link rel="stylesheet" href="css/responsive.css">
    
    <!-- Font Awesome for icons (or you can use your own icon set) -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
    <!-- Navigation -->
    <nav class="navbar" id="navbar">
        <div class="container">
            <div class="nav-wrapper">
                <a href="#home" class="logo">Portfolio</a>
                <button class="mobile-menu-toggle" id="mobileMenuToggle" aria-label="Toggle menu">
                    <span></span>
                    <span></span>
                    <span></span>
                </button>
                <ul class="nav-menu" id="navMenu">
                    <li><a href="#home" class="nav-link">Home</a></li>
                    <li><a href="#about" class="nav-link">About</a></li>
                    <li><a href="#projects" class="nav-link">Projects</a></li>
                    <li><a href="#resume" class="nav-link">Resume</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Main Content -->
    <main>
        <!-- Home Section -->
        <section id="home" class="hero-section">
            <div class="container">
                <div class="hero-content fade-in">
                    <div class="profile-image-wrapper">
                        <img src="assets/images/profile-photo.jpeg" alt="Profile Photo" class="profile-photo" id="profilePhoto">
                        <div class="profile-placeholder" id="profilePlaceholder">
                            <i class="fas fa-user"></i>
                        </div>
                    </div>
                    <div class="hero-text">
                        <h1>Your Name</h1>
                        <p class="hero-subtitle">Web Developer | Programmer | Creative Thinker</p>
                        <p class="hero-description">
                            Hi, I’m Xadica.
                            I am a student studying Information  Thechnology  currently taking the course SITE 1101: Principles of Information Systems. I am learning the basics of web development, including HTML, CSS, JavaScript, and how to use Git and GitHub for version control.
                        </p>
                        <div class="hero-buttons">
                            <a href="#projects" class="btn btn-primary">View Projects</a>
                            <a href="#about" class="btn btn-outline">Learn More</a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- About Section -->
        <section id="about" class="about-section">
            <div class="container">
                <h2 class="section-title fade-in">About Me</h2>
                <div class="about-content fade-in">
                    <div class="about-text">
                        <h3>Background</h3>
                        <p>
                            I am interested in technology and enjoy learning how websites and systems are built. This website is my personal portfolio where I share my background, skills, and the projects I have worked on during my studies.
                        </p>
                        
                        <h3>Qualifications</h3>
                        <ul class="qualifications-list">
                            <li><i class="fas fa-check-circle"></i> Bachelor's Degree in Information  Thechnology (or relevant field)</li>
                            <li><i class="fas fa-check-circle"></i> Web Development Certification</li>
                            <li><i class="fas fa-check-circle"></i> Proficient in HTML, CSS, JavaScript</li>
                            <li><i class="fas fa-check-circle"></i> Experience with modern frameworks and tools</li>
                        </ul>
                        
                        <h3>Activities & Interests</h3>
                        <p>
                            Beyond coding, I'm actively involved in various activities that enhance my skills:
                        </p>
                        <ul class="activities-list">
                            <li><i class="fas fa-code"></i> Participating in coding challenges and hackathons</li>
                            <li><i class="fas fa-users"></i> Contributing to open-source projects</li>
                            <li><i class="fas fa-book"></i> Continuous learning through online courses and tutorials</li>
                            <li><i class="fas fa-laptop-code"></i> Building personal projects to explore new technologies</li>
                            <li><i class="fas fa-graduation-cap"></i> Teaching and mentoring others in programming</li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- Projects Section -->
        <section id="projects" class="projects-section">
            <div class="container">
                <h2 class="section-title fade-in">My Projects</h2>
                <div class="projects-grid">
                    <!-- Project 1 -->
                    <article class="project-card card fade-in">
                        <div class="project-image-wrapper">
                            <img src="assets/images/project1-screenshot.jpg" alt="Project 1 Screenshot" class="project-image" id="project1Image" onerror="this.style.display='none'; document.getElementById('project1Placeholder').style.display='flex';">
                            <div class="project-placeholder" id="project1Placeholder">
                                <i class="fas fa-laptop-code"></i>
                                <span style="font-size: 16px; margin-top: 10px; font-weight: 600;">Project 1</span>
                            </div>
                        </div>
                        <div class="project-content">
                            <h3>Project 1</h3>
                            <p class="project-description">
                                This is my first major project. It demonstrates my skills in web development 
                                and showcases a complete application with modern design principles. The project 
                                includes responsive design, interactive features, and clean code architecture.
                            </p>
                            <div class="project-tech">
                                <span class="tech-tag">HTML</span>
                                <span class="tech-tag">CSS</span>
                                <span class="tech-tag">JavaScript</span>
                            </div>
                            <div class="project-links">
                                <a href="#" class="btn btn-primary" target="_blank" rel="noopener noreferrer">
                                    <i class="fas fa-external-link-alt"></i> Live Demo
                                </a>
                                <a href="#" class="btn btn-outline" target="_blank" rel="noopener noreferrer">
                                    <i class="fab fa-github"></i> View Code
                                </a>
                            </div>
                        </div>
                    </article>

                    <!-- Project 2 - Hour of Code -->
                    <article class="project-card card fade-in">
                        <div class="project-image-wrapper">
                            <img src="assets/images/project2-hour-of-code.jpg" alt="Hour of Code Project Screenshot" class="project-image" id="project2Image">
                            <div class="project-placeholder" id="project2Placeholder">
                                <i class="fas fa-image"></i>
                            </div>
                        </div>
                        <div class="project-content">
                            <h3>Hour of Code Project</h3>
                            <p class="project-description">
                                This project was created as part of the Hour of Code initiative. It's an 
                                educational web application designed to teach programming concepts in an 
                                interactive and engaging way. The project features gamified learning 
                                elements and step-by-step tutorials.
                            </p>
                            <div class="project-tech">
                                <span class="tech-tag">HTML</span>
                                <span class="tech-tag">CSS</span>
                                <span class="tech-tag">JavaScript</span>
                            </div>
                            <div class="project-links">
                                <a href="#" class="btn btn-primary" target="_blank" rel="noopener noreferrer">
                                    <i class="fas fa-external-link-alt"></i> Live Demo
                                </a>
                                <a href="#" class="btn btn-outline" target="_blank" rel="noopener noreferrer">
                                    <i class="fab fa-github"></i> View Code
                                </a>
                            </div>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- Resume Section -->
        <section id="resume" class="resume-section">
            <div class="container">
                <h2 class="section-title fade-in">Resume</h2>
                <div class="resume-content fade-in">
                    <div class="resume-card card">
                        <h3>Download My Resume</h3>
                        <p>Get a detailed overview of my experience, skills, and qualifications.</p>
                        <a href="assets/resume.pdf" class="btn btn-primary" download>
                            <i class="fas fa-download"></i> Download PDF
                        </a>
                    </div>
                    
                    <div class="resume-preview">
                        <h3>Quick Overview</h3>
                        <div class="resume-details">
                            <div class="resume-item">
                                <h4><i class="fas fa-briefcase"></i> Experience</h4>
                                <ul>
                                    <li>Web Developer - Company Name (2022 - Present)</li>
                                    <li>Junior Developer - Previous Company (2020 - 2022)</li>
                                </ul>
                            </div>
                            <div class="resume-item">
                                <h4><i class="fas fa-graduation-cap"></i> Education</h4>
                                <ul>
                                    <li>Bachelor's in Computer Science - University Name (2016 - 2020)</li>
                                    <li>Web Development Bootcamp - Institution Name (2020)</li>
                                </ul>
                            </div>
                            <div class="resume-item">
                                <h4><i class="fas fa-tools"></i> Skills</h4>
                                <div class="skills-grid">
                                    <span class="skill-item">HTML5</span>
                                    <span class="skill-item">CSS3</span>
                                    <span class="skill-item">JavaScript</span>
                                    <span class="skill-item">React</span>
                                    <span class="skill-item">Node.js</span>
                                    <span class="skill-item">Git</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="footer" id="footer">
        <div class="container">
            <div class="footer-content">
                <div class="footer-text">
                    <p>&copy; 2024 Your Name. All rights reserved.</p>
                    <p class="footer-note">Built with HTML, CSS, and JavaScript</p>
                </div>
                <div class="social-links">
                    <a href="https://github.com/yourusername" target="_blank" rel="noopener noreferrer" 
                       class="social-link" aria-label="GitHub Profile">
                        <i class="fab fa-github"></i>
                    </a>
                    <a href="https://www.codecademy.com/profiles/yourusername" target="_blank" rel="noopener noreferrer" 
                       class="social-link" aria-label="Codecademy Profile">
                        <i class="fas fa-code"></i>
                    </a>
                    <a href="https://linkedin.com/in/yourusername" target="_blank" rel="noopener noreferrer" 
                       class="social-link" aria-label="LinkedIn Profile">
                        <i class="fab fa-linkedin"></i>
                    </a>
                </div>
                <div class="repository-link">
                    <a href="https://github.com/yourusername/portfolio-website" target="_blank" rel="noopener noreferrer" 
                       class="repo-link">
                        <i class="fab fa-github"></i> View Source Code on GitHub
                    </a>
                </div>
            </div>
        </div>
    </footer>

    <!-- JavaScript Files -->
    <script src="js/main.js"></script>
</body>
</html>


```

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Personal Portfolio Website">
    <title>Your Name - Portfolio</title>
    
    <!-- CSS Files -->
    <link rel="stylesheet" href="css/reset.css">
    <link rel="stylesheet" href="css/variables.css">
    <link rel="stylesheet" href="css/base.css">
    <link rel="stylesheet" href="css/components.css">
    <link rel="stylesheet" href="css/layout.css">
    <link rel="stylesheet" href="css/responsive.css">
    
    <!-- Font Awesome for icons (or you can use your own icon set) -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
    <!-- Navigation -->
    <nav class="navbar" id="navbar">
        <div class="container">
            <div class="nav-wrapper">
                <a href="#home" class="logo">Portfolio</a>
                <button class="mobile-menu-toggle" id="mobileMenuToggle" aria-label="Toggle menu">
                    <span></span>
                    <span></span>
                    <span></span>
                </button>
                <ul class="nav-menu" id="navMenu">
                    <li><a href="#home" class="nav-link">Home</a></li>
                    <li><a href="#about" class="nav-link">About</a></li>
                    <li><a href="#projects" class="nav-link">Projects</a></li>
                    <li><a href="#resume" class="nav-link">Resume</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Main Content -->
    <main>
        <!-- Home Section -->
        <section id="home" class="hero-section">
            <div class="container">
                <div class="hero-content fade-in">
                    <div class="profile-image-wrapper">
                        <img src="assets/images/profile-photo.jpeg" alt="Profile Photo" class="profile-photo" id="profilePhoto">
                        <div class="profile-placeholder" id="profilePlaceholder">
                            <i class="fas fa-user"></i>
                        </div>
                    </div>
                    <div class="hero-text">
                        <h1>Your Name</h1>
                        <p class="hero-subtitle">Web Developer | Programmer | Creative Thinker</p>
                        <p class="hero-description">
                            Hi, I’m Xadica.
                            I am a student studying Information  Thechnology  currently taking the course SITE 1101: Principles of Information Systems. I am learning the basics of web development, including HTML, CSS, JavaScript, and how to use Git and GitHub for version control.
                        </p>
                        <div class="hero-buttons">
                            <a href="#projects" class="btn btn-primary">View Projects</a>
                            <a href="#about" class="btn btn-outline">Learn More</a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- About Section -->
        <section id="about" class="about-section">
            <div class="container">
                <h2 class="section-title fade-in">About Me</h2>
                <div class="about-content fade-in">
                    <div class="about-text">
                        <h3>Background</h3>
                        <p>
                            I am interested in technology and enjoy learning how websites and systems are built. This website is my personal portfolio where I share my background, skills, and the projects I have worked on during my studies.
                        </p>
                        
                        <h3>Qualifications</h3>
                        <ul class="qualifications-list">
                            <li><i class="fas fa-check-circle"></i> Bachelor's Degree in Information  Thechnology (or relevant field)</li>
                            <li><i class="fas fa-check-circle"></i> Web Development Certification</li>
                            <li><i class="fas fa-check-circle"></i> Proficient in HTML, CSS, JavaScript</li>
                            <li><i class="fas fa-check-circle"></i> Experience with modern frameworks and tools</li>
                        </ul>
                        
                        <h3>Activities & Interests</h3>
                        <p>
                            Beyond coding, I'm actively involved in various activities that enhance my skills:
                        </p>
                        <ul class="activities-list">
                            <li><i class="fas fa-code"></i> Participating in coding challenges and hackathons</li>
                            <li><i class="fas fa-users"></i> Contributing to open-source projects</li>
                            <li><i class="fas fa-book"></i> Continuous learning through online courses and tutorials</li>
                            <li><i class="fas fa-laptop-code"></i> Building personal projects to explore new technologies</li>
                            <li><i class="fas fa-graduation-cap"></i> Teaching and mentoring others in programming</li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- Projects Section -->
        <section id="projects" class="projects-section">
            <div class="container">
                <h2 class="section-title fade-in">My Projects</h2>
                <div class="projects-grid">
                    <!-- Project 1 -->
                    <article class="project-card card fade-in">
                        <div class="project-image-wrapper">
                            <img src="assets/images/project1-screenshot.jpg" alt="Project 1 Screenshot" class="project-image" id="project1Image" onerror="this.style.display='none'; document.getElementById('project1Placeholder').style.display='flex';">
                            <div class="project-placeholder" id="project1Placeholder">
                                <i class="fas fa-laptop-code"></i>
                                <span style="font-size: 16px; margin-top: 10px; font-weight: 600;">Project 1</span>
                            </div>
                        </div>
                        <div class="project-content">
                            <h3>Project 1</h3>
                            <p class="project-description">
                                This is my first major project. It demonstrates my skills in web development 
                                and showcases a complete application with modern design principles. The project 
                                includes responsive design, interactive features, and clean code architecture.
                            </p>
                            <div class="project-tech">
                                <span class="tech-tag">HTML</span>
                                <span class="tech-tag">CSS</span>
                                <span class="tech-tag">JavaScript</span>
                            </div>
                            <div class="project-links">
                                <a href="#" class="btn btn-primary" target="_blank" rel="noopener noreferrer">
                                    <i class="fas fa-external-link-alt"></i> Live Demo
                                </a>
                                <a href="#" class="btn btn-outline" target="_blank" rel="noopener noreferrer">
                                    <i class="fab fa-github"></i> View Code
                                </a>
                            </div>
                        </div>
                    </article>

                    <!-- Project 2 - Hour of Code -->
                    <article class="project-card card fade-in">
                        <div class="project-image-wrapper">
                            <img src="assets/images/project2-hour-of-code.jpg" alt="Hour of Code Project Screenshot" class="project-image" id="project2Image" onerror="this.style.display='none'; document.getElementById('project2Placeholder').style.display='flex';">
                            <div class="project-placeholder" id="project2Placeholder">
                                <i class="fas fa-graduation-cap"></i>
                                <span style="font-size: 16px; margin-top: 10px; font-weight: 600;">Hour of Code</span>
                            </div>
                        </div>
                        <div class="project-content">
                            <h3>Hour of Code Project</h3>
                            <p class="project-description">
                                This project was created as part of the Hour of Code initiative. It's an 
                                educational web application designed to teach programming concepts in an 
                                interactive and engaging way. The project features gamified learning 
                                elements and step-by-step tutorials.
                            </p>
                            <div class="project-tech">
                                <span class="tech-tag">HTML</span>
                                <span class="tech-tag">CSS</span>
                                <span class="tech-tag">JavaScript</span>
                            </div>
                            <div class="project-links">
                                <a href="#" class="btn btn-primary" target="_blank" rel="noopener noreferrer">
                                    <i class="fas fa-external-link-alt"></i> Live Demo
                                </a>
                                <a href="#" class="btn btn-outline" target="_blank" rel="noopener noreferrer">
                                    <i class="fab fa-github"></i> View Code
                                </a>
                            </div>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- Resume Section -->
        <section id="resume" class="resume-section">
            <div class="container">
                <h2 class="section-title fade-in">Resume</h2>
                <div class="resume-content fade-in">
                    <div class="resume-card card">
                        <h3>Download My Resume</h3>
                        <p>Get a detailed overview of my experience, skills, and qualifications.</p>
                        <a href="assets/resume.pdf" class="btn btn-primary" download>
                            <i class="fas fa-download"></i> Download PDF
                        </a>
                    </div>
                    
                    <div class="resume-preview">
                        <h3>Quick Overview</h3>
                        <div class="resume-details">
                            <div class="resume-item">
                                <h4><i class="fas fa-briefcase"></i> Experience</h4>
                                <ul>
                                    <li>Web Developer - Company Name (2022 - Present)</li>
                                    <li>Junior Developer - Previous Company (2020 - 2022)</li>
                                </ul>
                            </div>
                            <div class="resume-item">
                                <h4><i class="fas fa-graduation-cap"></i> Education</h4>
                                <ul>
                                    <li>Bachelor's in Computer Science - University Name (2016 - 2020)</li>
                                    <li>Web Development Bootcamp - Institution Name (2020)</li>
                                </ul>
                            </div>
                            <div class="resume-item">
                                <h4><i class="fas fa-tools"></i> Skills</h4>
                                <div class="skills-grid">
                                    <span class="skill-item">HTML5</span>
                                    <span class="skill-item">CSS3</span>
                                    <span class="skill-item">JavaScript</span>
                                    <span class="skill-item">React</span>
                                    <span class="skill-item">Node.js</span>
                                    <span class="skill-item">Git</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="footer" id="footer">
        <div class="container">
            <div class="footer-content">
                <div class="footer-text">
                    <p>&copy; 2024 Your Name. All rights reserved.</p>
                    <p class="footer-note">Built with HTML, CSS, and JavaScript</p>
                </div>
                <div class="social-links">
                    <a href="https://github.com/yourusername" target="_blank" rel="noopener noreferrer" 
                       class="social-link" aria-label="GitHub Profile">
                        <i class="fab fa-github"></i>
                    </a>
                    <a href="https://www.codecademy.com/profiles/yourusername" target="_blank" rel="noopener noreferrer" 
                       class="social-link" aria-label="Codecademy Profile">
                        <i class="fas fa-code"></i>
                    </a>
                    <a href="https://linkedin.com/in/yourusername" target="_blank" rel="noopener noreferrer" 
                       class="social-link" aria-label="LinkedIn Profile">
                        <i class="fab fa-linkedin"></i>
                    </a>
                </div>
                <div class="repository-link">
                    <a href="https://github.com/yourusername/portfolio-website" target="_blank" rel="noopener noreferrer" 
                       class="repo-link">
                        <i class="fab fa-github"></i> View Source Code on GitHub
                    </a>
                </div>
            </div>
        </div>
    </footer>

    <!-- JavaScript Files -->
    <script src="js/main.js"></script>
</body>
</html>


```

```css
/* Component Styles - Reusable UI components */

/* Buttons */
.btn {
    display: inline-block;
    padding: var(--spacing-sm) var(--spacing-lg);
    border-radius: var(--border-radius);
    font-weight: 600;
    transition: var(--transition);
    text-align: center;
    cursor: pointer;
}

.btn-primary {
    background-color: var(--primary-color);
    color: white;
}

.btn-primary:hover {
    background-color: #0056b3;
    transform: translateY(-2px);
    box-shadow: var(--box-shadow);
}

.btn-secondary {
    background-color: var(--secondary-color);
    color: white;
}

.btn-outline {
    border: 2px solid var(--primary-color);
    color: var(--primary-color);
    background: transparent;
}

.btn-outline:hover {
    background-color: var(--primary-color);
    color: white;
}

/* Cards */
.card {
    background: var(--bg-primary);
    border-radius: var(--border-radius);
    box-shadow: var(--box-shadow);
    padding: var(--spacing-lg);
    transition: var(--transition);
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

/* Navigation */
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: var(--bg-primary);
    box-shadow: var(--box-shadow);
    z-index: 1000;
    transition: var(--transition);
    padding: var(--spacing-sm) 0;
}

.navbar.scrolled {
    box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
    padding: var(--spacing-xs) 0;
}

.nav-wrapper {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: var(--font-size-xl);
    font-weight: 700;
    color: var(--primary-color);
}

.nav-menu {
    display: flex;
    gap: var(--spacing-lg);
    align-items: center;
}

.nav-link {
    color: var(--text-primary);
    font-weight: 500;
    transition: var(--transition);
    position: relative;
    padding: var(--spacing-xs) 0;
}

.nav-link:hover {
    color: var(--primary-color);
}

.nav-link::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 2px;
    background: var(--primary-color);
    transition: var(--transition);
}

.nav-link:hover::after,
.nav-link.active::after {
    width: 100%;
}

.nav-link.active {
    color: var(--primary-color);
}

.mobile-menu-toggle {
    display: none;
    flex-direction: column;
    gap: 4px;
    background: none;
    border: none;
    cursor: pointer;
    padding: var(--spacing-xs);
}

.mobile-menu-toggle span {
    width: 25px;
    height: 3px;
    background: var(--text-primary);
    transition: var(--transition);
    border-radius: 2px;
}

/* Hero Section */
.hero-section {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 80px;
    background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--bg-primary) 100%);
}

.hero-content {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: var(--spacing-2xl);
    align-items: center;
    justify-items: center;
}

.profile-image-wrapper {
    position: relative;
    width: 300px;
    height: 300px;
    margin: 0 auto;
    transition: var(--transition);
    display: flex;
    align-items: center;
    justify-content: center;
}

.profile-image-wrapper::before {
    content: '';
    position: absolute;
    top: -10px;
    left: -10px;
    right: -10px;
    bottom: -10px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--primary-color), var(--accent-color));
    opacity: 0;
    transition: var(--transition);
    z-index: -1;
}

.profile-image-wrapper:hover::before {
    opacity: 0.2;
}

.profile-image-wrapper:hover {
    transform: scale(1.05);
}

.profile-photo {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center center;
    border-radius: 50%;
    border: 5px solid var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.3);
    display: none;
    transition: var(--transition);
    background: var(--bg-primary);
    margin: 0 auto;
}

.profile-photo:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.4);
    border-color: var(--accent-color);
}

.profile-placeholder {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--bg-secondary), var(--bg-primary));
    border: 5px solid var(--primary-color);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 120px;
    color: var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.2);
    transition: var(--transition);
}

.profile-placeholder:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.3);
    transform: scale(1.05);
}

.profile-photo:not([src=""]) {
    display: block;
}

.profile-photo:not([src=""]) ~ .profile-placeholder {
    display: none;
}

/* Ensure image loads properly */
.profile-photo[src*="profile-photo"] {
    display: block;
}

.profile-photo[src*="profile-photo"] ~ .profile-placeholder {
    display: none;
}

/* Force display when image has valid src */
.profile-photo[src]:not([src=""]) {
    display: block !important;
}

.profile-photo[src]:not([src=""]) ~ .profile-placeholder {
    display: none !important;
}

.hero-text h1 {
    font-size: var(--font-size-3xl);
    margin-bottom: var(--spacing-sm);
}

.hero-subtitle {
    font-size: var(--font-size-lg);
    color: var(--primary-color);
    font-weight: 600;
    margin-bottom: var(--spacing-md);
}

.hero-description {
    font-size: var(--font-size-base);
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-lg);
}

.hero-buttons {
    display: flex;
    gap: var(--spacing-md);
    flex-wrap: wrap;
}

/* About Section */
.about-section {
    background: var(--bg-primary);
}

.about-content {
    max-width: 800px;
    margin: 0 auto;
}

.about-text h3 {
    color: var(--primary-color);
    margin-top: var(--spacing-lg);
    margin-bottom: var(--spacing-sm);
}

.about-text p {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.qualifications-list,
.activities-list {
    list-style: none;
    padding: 0;
    margin: var(--spacing-md) 0;
}

.qualifications-list li,
.activities-list li {
    padding: var(--spacing-sm) 0;
    color: var(--text-secondary);
    display: flex;
    align-items: flex-start;
    gap: var(--spacing-sm);
}

.qualifications-list li i,
.activities-list li i {
    color: var(--primary-color);
    margin-top: 4px;
    flex-shrink: 0;
}

/* Projects Section */
.projects-section {
    background: var(--bg-secondary);
}

.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: var(--spacing-xl);
}

.project-card {
    overflow: hidden;
}

.project-image-wrapper {
    width: 100%;
    height: 250px;
    overflow: hidden;
    position: relative;
    background: var(--bg-secondary);
    margin-bottom: var(--spacing-md);
}

.project-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: var(--transition);
    display: block;
    background: var(--bg-secondary);
}

.project-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    font-size: 60px;
    color: white;
    background: linear-gradient(135deg, var(--primary-color) 0%, var(--accent-color) 100%);
    position: relative;
    overflow: hidden;
}

.project-placeholder::before {
    content: '';
    position: absolute;
    top: -50%;
    left: -50%;
    width: 200%;
    height: 200%;
    background: repeating-linear-gradient(
        45deg,
        transparent,
        transparent 10px,
        rgba(255, 255, 255, 0.05) 10px,
        rgba(255, 255, 255, 0.05) 20px
    );
    animation: slide 20s linear infinite;
}

@keyframes slide {
    0% {
        transform: translate(0, 0);
    }
    100% {
        transform: translate(50px, 50px);
    }
}

.project-placeholder i {
    position: relative;
    z-index: 1;
    opacity: 0.9;
}

/* Specific styling for each project placeholder */
#project1Placeholder {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

#project2Placeholder {
    background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
}

.project-image:not([src=""]) {
    display: block;
}

.project-image:not([src=""]) ~ .project-placeholder {
    display: none;
}

.project-card:hover .project-image {
    transform: scale(1.1);
}

.project-content h3 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
}

.project-description {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.project-tech {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
    margin-bottom: var(--spacing-md);
}

.tech-tag {
    padding: var(--spacing-xs) var(--spacing-sm);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-size: var(--font-size-sm);
    font-weight: 600;
}

.project-links {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
}

.project-links .btn {
    flex: 1;
    min-width: 120px;
}

.project-links .btn i {
    margin-right: var(--spacing-xs);
}

/* Resume Section */
.resume-section {
    background: var(--bg-primary);
}

.resume-content {
    max-width: 900px;
    margin: 0 auto;
}

.resume-card {
    text-align: center;
    margin-bottom: var(--spacing-xl);
}

.resume-preview {
    margin-top: var(--spacing-xl);
}

.resume-details {
    display: grid;
    gap: var(--spacing-lg);
}

.resume-item h4 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
    display: flex;
    align-items: center;
    gap: var(--spacing-sm);
}

.resume-item h4 i {
    font-size: var(--font-size-lg);
}

.resume-item ul {
    list-style: none;
    padding-left: 0;
}

.resume-item ul li {
    padding: var(--spacing-xs) 0;
    color: var(--text-secondary);
    padding-left: var(--spacing-md);
    position: relative;
}

.resume-item ul li::before {
    content: '▸';
    position: absolute;
    left: 0;
    color: var(--primary-color);
}

.skills-grid {
    display: flex;
    flex-wrap: wrap;
    gap: var(--spacing-sm);
}

.skill-item {
    padding: var(--spacing-xs) var(--spacing-md);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-weight: 600;
    font-size: var(--font-size-sm);
}

/* Footer */
.footer {
    background-color: var(--bg-dark);
    color: white;
    padding: var(--spacing-xl) 0;
    text-align: center;
}

.footer-content {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-md);
    align-items: center;
}

.footer-text p {
    margin: var(--spacing-xs) 0;
    color: rgba(255, 255, 255, 0.8);
}

.footer-note {
    font-size: var(--font-size-sm);
}

.social-links {
    display: flex;
    gap: var(--spacing-lg);
    margin: var(--spacing-md) 0;
}

.social-link {
    width: 50px;
    height: 50px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.1);
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: var(--font-size-xl);
    transition: var(--transition);
}

.social-link:hover {
    background: var(--primary-color);
    transform: translateY(-3px);
    box-shadow: 0 4px 15px rgba(0, 123, 255, 0.4);
}

.repository-link {
    margin-top: var(--spacing-md);
}

.repo-link {
    color: white;
    display: inline-flex;
    align-items: center;
    gap: var(--spacing-sm);
    padding: var(--spacing-sm) var(--spacing-lg);
    background: rgba(255, 255, 255, 0.1);
    border-radius: var(--border-radius);
    transition: var(--transition);
}

.repo-link:hover {
    background: rgba(255, 255, 255, 0.2);
    transform: translateY(-2px);
}

.repo-link i {
    font-size: var(--font-size-lg);
}

/* Fade-in Animation */
.fade-in {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
}

.fade-in.visible {
    opacity: 1;
    transform: translateY(0);
}


```

```css
/* Component Styles - Reusable UI components */

/* Buttons */
.btn {
    display: inline-block;
    padding: var(--spacing-sm) var(--spacing-lg);
    border-radius: var(--border-radius);
    font-weight: 600;
    transition: var(--transition);
    text-align: center;
    cursor: pointer;
}

.btn-primary {
    background-color: var(--primary-color);
    color: white;
}

.btn-primary:hover {
    background-color: #0056b3;
    transform: translateY(-2px);
    box-shadow: var(--box-shadow);
}

.btn-secondary {
    background-color: var(--secondary-color);
    color: white;
}

.btn-outline {
    border: 2px solid var(--primary-color);
    color: var(--primary-color);
    background: transparent;
}

.btn-outline:hover {
    background-color: var(--primary-color);
    color: white;
}

/* Cards */
.card {
    background: var(--bg-primary);
    border-radius: var(--border-radius);
    box-shadow: var(--box-shadow);
    padding: var(--spacing-lg);
    transition: var(--transition);
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

/* Navigation */
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: var(--bg-primary);
    box-shadow: var(--box-shadow);
    z-index: 1000;
    transition: var(--transition);
    padding: var(--spacing-sm) 0;
}

.navbar.scrolled {
    box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
    padding: var(--spacing-xs) 0;
}

.nav-wrapper {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: var(--font-size-xl);
    font-weight: 700;
    color: var(--primary-color);
}

.nav-menu {
    display: flex;
    gap: var(--spacing-lg);
    align-items: center;
}

.nav-link {
    color: var(--text-primary);
    font-weight: 500;
    transition: var(--transition);
    position: relative;
    padding: var(--spacing-xs) 0;
}

.nav-link:hover {
    color: var(--primary-color);
}

.nav-link::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 2px;
    background: var(--primary-color);
    transition: var(--transition);
}

.nav-link:hover::after,
.nav-link.active::after {
    width: 100%;
}

.nav-link.active {
    color: var(--primary-color);
}

.mobile-menu-toggle {
    display: none;
    flex-direction: column;
    gap: 4px;
    background: none;
    border: none;
    cursor: pointer;
    padding: var(--spacing-xs);
}

.mobile-menu-toggle span {
    width: 25px;
    height: 3px;
    background: var(--text-primary);
    transition: var(--transition);
    border-radius: 2px;
}

/* Hero Section */
.hero-section {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 80px;
    background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--bg-primary) 100%);
}

.hero-content {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: var(--spacing-2xl);
    align-items: center;
    justify-items: center;
}

.profile-image-wrapper {
    position: relative;
    width: 300px;
    height: 300px;
    margin: 0 auto;
    transition: var(--transition);
    display: flex;
    align-items: center;
    justify-content: center;
}

.profile-image-wrapper::before {
    content: '';
    position: absolute;
    top: -10px;
    left: -10px;
    right: -10px;
    bottom: -10px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--primary-color), var(--accent-color));
    opacity: 0;
    transition: var(--transition);
    z-index: -1;
}

.profile-image-wrapper:hover::before {
    opacity: 0.2;
}

.profile-image-wrapper:hover {
    transform: scale(1.05);
}

.profile-photo {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center center;
    border-radius: 50%;
    border: 5px solid var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.3);
    display: none;
    transition: var(--transition);
    background: var(--bg-primary);
    margin: 0 auto;
}

.profile-photo:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.4);
    border-color: var(--accent-color);
}

.profile-placeholder {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--bg-secondary), var(--bg-primary));
    border: 5px solid var(--primary-color);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 120px;
    color: var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.2);
    transition: var(--transition);
}

.profile-placeholder:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.3);
    transform: scale(1.05);
}

.profile-photo:not([src=""]) {
    display: block;
}

.profile-photo:not([src=""]) ~ .profile-placeholder {
    display: none;
}

/* Ensure image loads properly */
.profile-photo[src*="profile-photo"] {
    display: block;
}

.profile-photo[src*="profile-photo"] ~ .profile-placeholder {
    display: none;
}

/* Force display when image has valid src */
.profile-photo[src]:not([src=""]) {
    display: block !important;
}

.profile-photo[src]:not([src=""]) ~ .profile-placeholder {
    display: none !important;
}

.hero-text h1 {
    font-size: var(--font-size-3xl);
    margin-bottom: var(--spacing-sm);
}

.hero-subtitle {
    font-size: var(--font-size-lg);
    color: var(--primary-color);
    font-weight: 600;
    margin-bottom: var(--spacing-md);
}

.hero-description {
    font-size: var(--font-size-base);
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-lg);
}

.hero-buttons {
    display: flex;
    gap: var(--spacing-md);
    flex-wrap: wrap;
}

/* About Section */
.about-section {
    background: var(--bg-primary);
}

.about-content {
    max-width: 800px;
    margin: 0 auto;
}

.about-text h3 {
    color: var(--primary-color);
    margin-top: var(--spacing-lg);
    margin-bottom: var(--spacing-sm);
}

.about-text p {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.qualifications-list,
.activities-list {
    list-style: none;
    padding: 0;
    margin: var(--spacing-md) 0;
}

.qualifications-list li,
.activities-list li {
    padding: var(--spacing-sm) 0;
    color: var(--text-secondary);
    display: flex;
    align-items: flex-start;
    gap: var(--spacing-sm);
}

.qualifications-list li i,
.activities-list li i {
    color: var(--primary-color);
    margin-top: 4px;
    flex-shrink: 0;
}

/* Projects Section */
.projects-section {
    background: var(--bg-secondary);
}

.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: var(--spacing-xl);
}

.project-card {
    overflow: hidden;
}

.project-image-wrapper {
    width: 100%;
    height: 250px;
    overflow: hidden;
    position: relative;
    background: var(--bg-secondary);
    margin-bottom: var(--spacing-md);
}

.project-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: var(--transition);
    display: block;
    background: var(--bg-secondary);
}

.project-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    font-size: 60px;
    color: white;
    background: linear-gradient(135deg, var(--primary-color) 0%, var(--accent-color) 100%);
    position: relative;
    overflow: hidden;
}

.project-placeholder::before {
    content: '';
    position: absolute;
    top: -50%;
    left: -50%;
    width: 200%;
    height: 200%;
    background: repeating-linear-gradient(
        45deg,
        transparent,
        transparent 10px,
        rgba(255, 255, 255, 0.05) 10px,
        rgba(255, 255, 255, 0.05) 20px
    );
    animation: slide 20s linear infinite;
}

@keyframes slide {
    0% {
        transform: translate(0, 0);
    }
    100% {
        transform: translate(50px, 50px);
    }
}

.project-placeholder i {
    position: relative;
    z-index: 1;
    opacity: 0.9;
}

/* Specific styling for each project placeholder */
#project1Placeholder {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

#project2Placeholder {
    background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
}

/* Show placeholder by default, hide when image loads successfully */
.project-image-wrapper:has(.project-image[src]:not([src=""])) .project-placeholder {
    display: none;
}

/* Fallback for browsers that don't support :has() */
.project-image[src]:not([src=""]) ~ .project-placeholder {
    display: none;
}

/* Show placeholder when image fails to load or doesn't exist */
.project-image[src=""],
.project-image:not([src]) {
    display: none;
}

.project-image[src=""], 
.project-image:not([src]),
.project-image[src=""] ~ .project-placeholder,
.project-image:not([src]) ~ .project-placeholder {
    /* Placeholder will show */
}

.project-card:hover .project-image {
    transform: scale(1.1);
}

.project-content h3 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
}

.project-description {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.project-tech {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
    margin-bottom: var(--spacing-md);
}

.tech-tag {
    padding: var(--spacing-xs) var(--spacing-sm);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-size: var(--font-size-sm);
    font-weight: 600;
}

.project-links {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
}

.project-links .btn {
    flex: 1;
    min-width: 120px;
}

.project-links .btn i {
    margin-right: var(--spacing-xs);
}

/* Resume Section */
.resume-section {
    background: var(--bg-primary);
}

.resume-content {
    max-width: 900px;
    margin: 0 auto;
}

.resume-card {
    text-align: center;
    margin-bottom: var(--spacing-xl);
}

.resume-preview {
    margin-top: var(--spacing-xl);
}

.resume-details {
    display: grid;
    gap: var(--spacing-lg);
}

.resume-item h4 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
    display: flex;
    align-items: center;
    gap: var(--spacing-sm);
}

.resume-item h4 i {
    font-size: var(--font-size-lg);
}

.resume-item ul {
    list-style: none;
    padding-left: 0;
}

.resume-item ul li {
    padding: var(--spacing-xs) 0;
    color: var(--text-secondary);
    padding-left: var(--spacing-md);
    position: relative;
}

.resume-item ul li::before {
    content: '▸';
    position: absolute;
    left: 0;
    color: var(--primary-color);
}

.skills-grid {
    display: flex;
    flex-wrap: wrap;
    gap: var(--spacing-sm);
}

.skill-item {
    padding: var(--spacing-xs) var(--spacing-md);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-weight: 600;
    font-size: var(--font-size-sm);
}

/* Footer */
.footer {
    background-color: var(--bg-dark);
    color: white;
    padding: var(--spacing-xl) 0;
    text-align: center;
}

.footer-content {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-md);
    align-items: center;
}

.footer-text p {
    margin: var(--spacing-xs) 0;
    color: rgba(255, 255, 255, 0.8);
}

.footer-note {
    font-size: var(--font-size-sm);
}

.social-links {
    display: flex;
    gap: var(--spacing-lg);
    margin: var(--spacing-md) 0;
}

.social-link {
    width: 50px;
    height: 50px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.1);
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: var(--font-size-xl);
    transition: var(--transition);
}

.social-link:hover {
    background: var(--primary-color);
    transform: translateY(-3px);
    box-shadow: 0 4px 15px rgba(0, 123, 255, 0.4);
}

.repository-link {
    margin-top: var(--spacing-md);
}

.repo-link {
    color: white;
    display: inline-flex;
    align-items: center;
    gap: var(--spacing-sm);
    padding: var(--spacing-sm) var(--spacing-lg);
    background: rgba(255, 255, 255, 0.1);
    border-radius: var(--border-radius);
    transition: var(--transition);
}

.repo-link:hover {
    background: rgba(255, 255, 255, 0.2);
    transform: translateY(-2px);
}

.repo-link i {
    font-size: var(--font-size-lg);
}

/* Fade-in Animation */
.fade-in {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
}

.fade-in.visible {
    opacity: 1;
    transform: translateY(0);
}


```


Simplifying the CSS logic so the default images display correctly:


```css
/* Component Styles - Reusable UI components */

/* Buttons */
.btn {
    display: inline-block;
    padding: var(--spacing-sm) var(--spacing-lg);
    border-radius: var(--border-radius);
    font-weight: 600;
    transition: var(--transition);
    text-align: center;
    cursor: pointer;
}

.btn-primary {
    background-color: var(--primary-color);
    color: white;
}

.btn-primary:hover {
    background-color: #0056b3;
    transform: translateY(-2px);
    box-shadow: var(--box-shadow);
}

.btn-secondary {
    background-color: var(--secondary-color);
    color: white;
}

.btn-outline {
    border: 2px solid var(--primary-color);
    color: var(--primary-color);
    background: transparent;
}

.btn-outline:hover {
    background-color: var(--primary-color);
    color: white;
}

/* Cards */
.card {
    background: var(--bg-primary);
    border-radius: var(--border-radius);
    box-shadow: var(--box-shadow);
    padding: var(--spacing-lg);
    transition: var(--transition);
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

/* Navigation */
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: var(--bg-primary);
    box-shadow: var(--box-shadow);
    z-index: 1000;
    transition: var(--transition);
    padding: var(--spacing-sm) 0;
}

.navbar.scrolled {
    box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
    padding: var(--spacing-xs) 0;
}

.nav-wrapper {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: var(--font-size-xl);
    font-weight: 700;
    color: var(--primary-color);
}

.nav-menu {
    display: flex;
    gap: var(--spacing-lg);
    align-items: center;
}

.nav-link {
    color: var(--text-primary);
    font-weight: 500;
    transition: var(--transition);
    position: relative;
    padding: var(--spacing-xs) 0;
}

.nav-link:hover {
    color: var(--primary-color);
}

.nav-link::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 2px;
    background: var(--primary-color);
    transition: var(--transition);
}

.nav-link:hover::after,
.nav-link.active::after {
    width: 100%;
}

.nav-link.active {
    color: var(--primary-color);
}

.mobile-menu-toggle {
    display: none;
    flex-direction: column;
    gap: 4px;
    background: none;
    border: none;
    cursor: pointer;
    padding: var(--spacing-xs);
}

.mobile-menu-toggle span {
    width: 25px;
    height: 3px;
    background: var(--text-primary);
    transition: var(--transition);
    border-radius: 2px;
}

/* Hero Section */
.hero-section {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 80px;
    background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--bg-primary) 100%);
}

.hero-content {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: var(--spacing-2xl);
    align-items: center;
    justify-items: center;
}

.profile-image-wrapper {
    position: relative;
    width: 300px;
    height: 300px;
    margin: 0 auto;
    transition: var(--transition);
    display: flex;
    align-items: center;
    justify-content: center;
}

.profile-image-wrapper::before {
    content: '';
    position: absolute;
    top: -10px;
    left: -10px;
    right: -10px;
    bottom: -10px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--primary-color), var(--accent-color));
    opacity: 0;
    transition: var(--transition);
    z-index: -1;
}

.profile-image-wrapper:hover::before {
    opacity: 0.2;
}

.profile-image-wrapper:hover {
    transform: scale(1.05);
}

.profile-photo {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center center;
    border-radius: 50%;
    border: 5px solid var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.3);
    display: none;
    transition: var(--transition);
    background: var(--bg-primary);
    margin: 0 auto;
}

.profile-photo:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.4);
    border-color: var(--accent-color);
}

.profile-placeholder {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--bg-secondary), var(--bg-primary));
    border: 5px solid var(--primary-color);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 120px;
    color: var(--primary-color);
    box-shadow: 0 10px 30px rgba(0, 123, 255, 0.2);
    transition: var(--transition);
}

.profile-placeholder:hover {
    box-shadow: 0 15px 40px rgba(0, 123, 255, 0.3);
    transform: scale(1.05);
}

.profile-photo:not([src=""]) {
    display: block;
}

.profile-photo:not([src=""]) ~ .profile-placeholder {
    display: none;
}

/* Ensure image loads properly */
.profile-photo[src*="profile-photo"] {
    display: block;
}

.profile-photo[src*="profile-photo"] ~ .profile-placeholder {
    display: none;
}

/* Force display when image has valid src */
.profile-photo[src]:not([src=""]) {
    display: block !important;
}

.profile-photo[src]:not([src=""]) ~ .profile-placeholder {
    display: none !important;
}

.hero-text h1 {
    font-size: var(--font-size-3xl);
    margin-bottom: var(--spacing-sm);
}

.hero-subtitle {
    font-size: var(--font-size-lg);
    color: var(--primary-color);
    font-weight: 600;
    margin-bottom: var(--spacing-md);
}

.hero-description {
    font-size: var(--font-size-base);
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-lg);
}

.hero-buttons {
    display: flex;
    gap: var(--spacing-md);
    flex-wrap: wrap;
}

/* About Section */
.about-section {
    background: var(--bg-primary);
}

.about-content {
    max-width: 800px;
    margin: 0 auto;
}

.about-text h3 {
    color: var(--primary-color);
    margin-top: var(--spacing-lg);
    margin-bottom: var(--spacing-sm);
}

.about-text p {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.qualifications-list,
.activities-list {
    list-style: none;
    padding: 0;
    margin: var(--spacing-md) 0;
}

.qualifications-list li,
.activities-list li {
    padding: var(--spacing-sm) 0;
    color: var(--text-secondary);
    display: flex;
    align-items: flex-start;
    gap: var(--spacing-sm);
}

.qualifications-list li i,
.activities-list li i {
    color: var(--primary-color);
    margin-top: 4px;
    flex-shrink: 0;
}

/* Projects Section */
.projects-section {
    background: var(--bg-secondary);
}

.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: var(--spacing-xl);
}

.project-card {
    overflow: hidden;
}

.project-image-wrapper {
    width: 100%;
    height: 250px;
    overflow: hidden;
    position: relative;
    background: var(--bg-secondary);
    margin-bottom: var(--spacing-md);
}

.project-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: var(--transition);
    display: none;
    background: var(--bg-secondary);
}

.project-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    font-size: 60px;
    color: white;
    background: linear-gradient(135deg, var(--primary-color) 0%, var(--accent-color) 100%);
    position: relative;
    overflow: hidden;
}

.project-placeholder::before {
    content: '';
    position: absolute;
    top: -50%;
    left: -50%;
    width: 200%;
    height: 200%;
    background: repeating-linear-gradient(
        45deg,
        transparent,
        transparent 10px,
        rgba(255, 255, 255, 0.05) 10px,
        rgba(255, 255, 255, 0.05) 20px
    );
    animation: slide 20s linear infinite;
}

@keyframes slide {
    0% {
        transform: translate(0, 0);
    }
    100% {
        transform: translate(50px, 50px);
    }
}

.project-placeholder i {
    position: relative;
    z-index: 1;
    opacity: 0.9;
}

.project-placeholder span {
    position: relative;
    z-index: 1;
    font-family: var(--font-primary);
}

/* Specific styling for each project placeholder */
#project1Placeholder {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

#project2Placeholder {
    background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
}

/* Show image when it loads successfully, hide placeholder */
.project-image[src]:not([src=""]) {
    display: block;
}

.project-image[src]:not([src=""]) ~ .project-placeholder {
    display: none;
}

.project-card:hover .project-image {
    transform: scale(1.1);
}

.project-content h3 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
}

.project-description {
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: var(--spacing-md);
}

.project-tech {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
    margin-bottom: var(--spacing-md);
}

.tech-tag {
    padding: var(--spacing-xs) var(--spacing-sm);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-size: var(--font-size-sm);
    font-weight: 600;
}

.project-links {
    display: flex;
    gap: var(--spacing-sm);
    flex-wrap: wrap;
}

.project-links .btn {
    flex: 1;
    min-width: 120px;
}

.project-links .btn i {
    margin-right: var(--spacing-xs);
}

/* Resume Section */
.resume-section {
    background: var(--bg-primary);
}

.resume-content {
    max-width: 900px;
    margin: 0 auto;
}

.resume-card {
    text-align: center;
    margin-bottom: var(--spacing-xl);
}

.resume-preview {
    margin-top: var(--spacing-xl);
}

.resume-details {
    display: grid;
    gap: var(--spacing-lg);
}

.resume-item h4 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
    display: flex;
    align-items: center;
    gap: var(--spacing-sm);
}

.resume-item h4 i {
    font-size: var(--font-size-lg);
}

.resume-item ul {
    list-style: none;
    padding-left: 0;
}

.resume-item ul li {
    padding: var(--spacing-xs) 0;
    color: var(--text-secondary);
    padding-left: var(--spacing-md);
    position: relative;
}

.resume-item ul li::before {
    content: '▸';
    position: absolute;
    left: 0;
    color: var(--primary-color);
}

.skills-grid {
    display: flex;
    flex-wrap: wrap;
    gap: var(--spacing-sm);
}

.skill-item {
    padding: var(--spacing-xs) var(--spacing-md);
    background: var(--bg-secondary);
    color: var(--primary-color);
    border-radius: var(--border-radius);
    font-weight: 600;
    font-size: var(--font-size-sm);
}

/* Footer */
.footer {
    background-color: var(--bg-dark);
    color: white;
    padding: var(--spacing-xl) 0;
    text-align: center;
}

.footer-content {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-md);
    align-items: center;
}

.footer-text p {
    margin: var(--spacing-xs) 0;
    color: rgba(255, 255, 255, 0.8);
}

.footer-note {
    font-size: var(--font-size-sm);
}

.social-links {
    display: flex;
    gap: var(--spacing-lg);
    margin: var(--spacing-md) 0;
}

.social-link {
    width: 50px;
    height: 50px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.1);
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: var(--font-size-xl);
    transition: var(--transition);
}

.social-link:hover {
    background: var(--primary-color);
    transform: translateY(-3px);
    box-shadow: 0 4px 15px rgba(0, 123, 255, 0.4);
}

.repository-link {
    margin-top: var(--spacing-md);
}

.repo-link {
    color: white;
    display: inline-flex;
    align-items: center;
    gap: var(--spacing-sm);
    padding: var(--spacing-sm) var(--spacing-lg);
    background: rgba(255, 255, 255, 0.1);
    border-radius: var(--border-radius);
    transition: var(--transition);
}

.repo-link:hover {
    background: rgba(255, 255, 255, 0.2);
    transform: translateY(-2px);
}

.repo-link i {
    font-size: var(--font-size-lg);
}

/* Fade-in Animation */
.fade-in {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
}

.fade-in.visible {
    opacity: 1;
    transform: translateY(0);
}


```

```javascript
// Main JavaScript file - Entry point for all functionality

// Wait for DOM to be fully loaded
document.addEventListener('DOMContentLoaded', function() {
    // Initialize all functionality
    initNavigation();
    initScrollEffects();
    initAnimations();
    initImagePlaceholders();
});

// Navigation functionality
function initNavigation() {
    const navbar = document.getElementById('navbar');
    const mobileMenuToggle = document.getElementById('mobileMenuToggle');
    const navMenu = document.getElementById('navMenu');
    const navLinks = document.querySelectorAll('.nav-link');
    
    // Add scroll effect to navbar
    window.addEventListener('scroll', function() {
        if (window.scrollY > 50) {
            navbar.classList.add('scrolled');
        } else {
            navbar.classList.remove('scrolled');
        }
    });
    
    // Mobile menu toggle
    if (mobileMenuToggle) {
        mobileMenuToggle.addEventListener('click', function() {
            navMenu.classList.toggle('active');
            this.classList.toggle('active');
        });
    }
    
    // Close mobile menu when clicking on a link
    navLinks.forEach(link => {
        link.addEventListener('click', function() {
            navMenu.classList.remove('active');
            if (mobileMenuToggle) {
                mobileMenuToggle.classList.remove('active');
            }
        });
    });
    
    // Smooth scroll for anchor links
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function(e) {
            const href = this.getAttribute('href');
            if (href === '#') return;
            
            e.preventDefault();
            const target = document.querySelector(href);
            if (target) {
                const offsetTop = target.offsetTop - 70; // Account for fixed navbar
                window.scrollTo({
                    top: offsetTop,
                    behavior: 'smooth'
                });
            }
        });
    });
    
    // Highlight active nav link on scroll
    window.addEventListener('scroll', function() {
        const sections = document.querySelectorAll('section[id]');
        const scrollY = window.pageYOffset;
        
        sections.forEach(section => {
            const sectionHeight = section.offsetHeight;
            const sectionTop = section.offsetTop - 100;
            const sectionId = section.getAttribute('id');
            
            if (scrollY > sectionTop && scrollY <= sectionTop + sectionHeight) {
                navLinks.forEach(link => {
                    link.classList.remove('active');
                    if (link.getAttribute('href') === `#${sectionId}`) {
                        link.classList.add('active');
                    }
                });
            }
        });
    });
}

// Scroll effects
function initScrollEffects() {
    // Add scroll reveal animations
    const observerOptions = {
        threshold: 0.1,
        rootMargin: '0px 0px -50px 0px'
    };
    
    const observer = new IntersectionObserver(function(entries) {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                entry.target.classList.add('visible');
            }
        });
    }, observerOptions);
    
    // Observe elements with fade-in class
    document.querySelectorAll('.fade-in').forEach(el => {
        observer.observe(el);
    });
}

// Handle image placeholders
function initImagePlaceholders() {
    // Check if profile photo exists
    const profilePhoto = document.getElementById('profilePhoto');
    const profilePlaceholder = document.getElementById('profilePlaceholder');
    
    if (profilePhoto) {
        // Try to load the image
        const img = new Image();
        img.onload = function() {
            // Image loaded successfully
            profilePhoto.style.display = 'block';
            if (profilePlaceholder) {
                profilePlaceholder.style.display = 'none';
            }
        };
        img.onerror = function() {
            // Image failed to load, show placeholder
            profilePhoto.style.display = 'none';
            if (profilePlaceholder) {
                profilePlaceholder.style.display = 'flex';
            }
        };
        img.src = profilePhoto.src;
    }
    
    // Check project images
    const projectImages = document.querySelectorAll('.project-image');
    projectImages.forEach(img => {
        // Check if image source exists and is valid
        const checkImage = () => {
            if (!img.src || img.src.includes('screenshot.jpg') || img.src.includes('hour-of-code.jpg')) {
                // Invalid or placeholder src, show default placeholder
                img.style.display = 'none';
                const placeholder = img.nextElementSibling;
                if (placeholder && placeholder.classList.contains('project-placeholder')) {
                    placeholder.style.display = 'flex';
                }
                return;
            }
            
            // Try to load the image
            const testImg = new Image();
            testImg.onload = function() {
                // Image exists and loaded successfully
                img.style.display = 'block';
                const placeholder = img.nextElementSibling;
                if (placeholder && placeholder.classList.contains('project-placeholder')) {
                    placeholder.style.display = 'none';
                }
            };
            testImg.onerror = function() {
                // Image failed to load, show default placeholder
                img.style.display = 'none';
                const placeholder = img.nextElementSibling;
                if (placeholder && placeholder.classList.contains('project-placeholder')) {
                    placeholder.style.display = 'flex';
                }
            };
            testImg.src = img.src;
        };
        
        // Also handle direct error events
        img.addEventListener('error', function() {
            this.style.display = 'none';
            const placeholder = this.nextElementSibling;
            if (placeholder && placeholder.classList.contains('project-placeholder')) {
                placeholder.style.display = 'flex';
            }
        });
        
        img.addEventListener('load', function() {
            // Image loaded successfully
            this.style.display = 'block';
            const placeholder = this.nextElementSibling;
            if (placeholder && placeholder.classList.contains('project-placeholder')) {
                placeholder.style.display = 'none';
            }
        });
        
        // Initial check
        checkImage();
    });
}

// Animation initialization
function initAnimations() {
    // Add any additional animations here
    console.log('Portfolio website initialized');
    
    // Add active class to first nav link on load
    const firstNavLink = document.querySelector('.nav-link');
    if (firstNavLink) {
        firstNavLink.classList.add('active');
    }
}


```


Default project images are set up. Here's what was added:

## Default project images

### Visual design
1. Gradient backgrounds:
   - Project 1: Purple gradient (#667eea to #764ba2)
   - Hour of Code: Pink gradient (#f093fb to #f5576c)
2. Icons:
   - Project 1: Laptop code icon
   - Hour of Code: Graduation cap icon
3. Labels: Project names displayed on the placeholder
4. Animated pattern: Subtle diagonal stripe animation

### Functionality
- Shows by default when images are missing
- Automatically hides when real images load
- Error handling: Falls back to placeholder if an image fails to load
- Responsive: Works on all screen sizes

### How it works
- If `project1-screenshot.jpg` or `project2-hour-of-code.jpg` exist, they display
- If they don't exist or fail to load, the styled placeholder shows
- Each project has a unique color scheme and icon

The default images are now active. When you add real project screenshots, they'll replace the placeholders automatically. The placeholders provide a clean look until you add your screenshots.

Want to adjust colors, icons, or styling?

