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

