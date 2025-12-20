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

