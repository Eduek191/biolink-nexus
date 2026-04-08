# Link-in-Bio Customization Guide

This template is fully reusable and can be customized for any creator, product manager, or professional. Here's how to personalize it:

## Quick Customization

### 1. **Profile Information**
Replace the following in the HTML:

```html
<!-- Change the profile name -->
<h1 class="profile-name">Your Name Here</h1>

<!-- Change the title -->
<p class="profile-title">Your Title • Your Role</p>

<!-- Change the tagline -->
<p class="profile-tagline">Your bio here. What do you do? What are you passionate about?</p>

<!-- Change the profile image -->
<img src="YOUR_IMAGE_URL" alt="Your Name">
```

### 2. **Profile Image**
You have three options:

**Option A: Use a real image**
- Upload your image and replace the URL in the `<img src="">` tag
- Recommended size: 400x400px (will be shown at 120x120px)

**Option B: Use a generated avatar (default)**
- The template uses DiceBear API for random avatars
- To personalize: Replace the seed value
- `https://api.dicebear.com/7.x/avataaars/svg?seed=YourName`

**Option C: Upload custom image**
- Replace the entire image URL with your image path

### 3. **Social Links & Buttons**
Edit each link button:

```html
<a href="YOUR_URL" class="link-button" target="_blank" rel="noopener noreferrer">
  <span class="link-icon">ICON</span>
  <span>Button Label</span>
</a>
```

**Common icon options:**
- 🔗 General link
- 𝕏 Twitter/X
- in LinkedIn (or use 💼)
- 📁 Portfolio
- 📧 Email
- 🎥 YouTube
- 📸 Instagram
- 💬 Discord
- 🔮 Website/Blog

**Example social URLs:**
- Twitter: `https://twitter.com/yourusername`
- LinkedIn: `https://linkedin.com/in/yourprofile`
- Portfolio: `https://yourportfolio.com`
- Email: `mailto:you@example.com`

### 4. **CTA Button**
Change the "Work with me" text:

```html
<button class="cta-button" onclick="openContactModal()">Your CTA Text →</button>
```

## Advanced Customization

### Color Scheme
Modify the CSS variables at the top of the `<style>` section:

```css
:root {
  --bg-primary: #0a0e27;          /* Main background */
  --bg-secondary: #12172f;        /* Button background */
  --text-primary: #f8fafc;        /* Main text color */
  --text-secondary: #cbd5e1;      /* Secondary text */
  --accent: #3b82f6;              /* Blue accent (buttons, links) */
  --accent-hover: #2563eb;        /* Darker blue on hover */
  --border: #1e293b;              /* Border color */
}
```

### Light Mode Theme
Replace the CSS variables with:

```css
:root {
  --bg-primary: #ffffff;
  --bg-secondary: #f1f5f9;
  --text-primary: #1e293b;
  --text-secondary: #475569;
  --accent: #3b82f6;
  --accent-hover: #2563eb;
  --border: #e2e8f0;
}
```

### Font Changes
Modify the body font-family to use different fonts:

```css
body {
  font-family: 'Georgia', serif;  /* For elegant look */
  /* or */
  font-family: 'Courier New', monospace;  /* For technical look */
  /* or */
  font-family: 'Comic Sans MS', cursive;  /* For playful look */
}
```

### Contact Form
To make the form functional, you'll need to set up a backend endpoint. Modify the `handleSubmit` function in the script:

```javascript
async function handleSubmit(event) {
  event.preventDefault();
  
  const formData = {
    name: document.getElementById('name').value,
    email: document.getElementById('email').value,
    company: document.getElementById('company').value,
    message: document.getElementById('message').value
  };

  // Send to your backend
  const response = await fetch('YOUR_BACKEND_URL/api/contact', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(formData)
  });

  if (response.ok) {
    closeContactModal();
    showSuccessToast();
  }
}
```

## Mobile First Design

The site is already fully responsive. Key breakpoints:
- **Mobile**: < 480px (optimized typography and spacing)
- **Tablet**: 480px - 768px (maintains proportions)
- **Desktop**: > 768px (full experience)

## Performance Tips

1. **Optimize images**: Use WebP format if possible
2. **Use SVG icons**: For sharper appearance at any size
3. **Lazy load images**: Add `loading="lazy"` to image tags
4. **Minimize CSS**: Remove unused styles before deployment

## SEO Optimization

Update the `<title>` and add meta tags:

```html
<title>Your Name - Your Role | Creator/PM</title>
<meta name="description" content="Your short bio or value proposition">
<meta property="og:title" content="Your Name">
<meta property="og:description" content="Your bio">
<meta property="og:image" content="URL_TO_YOUR_PROFILE_IMAGE">
```

## Hosting

Deploy this single HTML file to:
- **Vercel** (free, fast, simple)
- **Netlify** (free, easy)
- **GitHub Pages** (free)
- **Cloudflare Pages** (free, very fast)
- Any web host (upload index.html only)

## Troubleshooting

**Modal won't close?**
- Check browser console for JavaScript errors
- Ensure modal IDs match in HTML and JavaScript

**Links not working?**
- Verify URLs include `https://`
- Check `target="_blank"` is present

**Image not showing?**
- Verify the image URL is correct
- Check browser console for broken image warnings
- Use absolute URLs instead of relative paths

## Questions?

This template is designed to be self-contained and require no build tools or dependencies. Simply edit the HTML file and you're done!