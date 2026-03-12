# Department of Homeland Security - FiveM Server Website

A professional, modern website for a Department of Homeland Security department on a FiveM (GTA V Roleplay) server.

## 📋 Features

- **Professional Design**: Government-style website with official colors (dark blue and red)
- **Responsive Layout**: Mobile-friendly design that works on all devices
- **Multiple Sections**:
  - Home/Hero Section with call-to-action buttons
  - About DHS with mission statement
  - Divisions/Departments showcase (6 different divisions)
  - Requirements to join
  - Recruitment/Application Form
  - Contact Information
- **Interactive Elements**:
  - Smooth scrolling navigation
  - Hover animations on cards
  - Scroll-triggered animations
  - Form validation

## 📁 Files Included

- **index.html** - Main website structure
- **styles.css** - Complete styling with responsive design
- **script.js** - Interactive functionality and animations
- **README.md** - This file

## 🚀 Getting Started

### Option 1: Local Testing
1. Open `index.html` in any web browser
2. Navigate through the site using the menu
3. Test the application form

### Option 2: Host on a Server
You can host this website using:

#### Free Hosting Options:
- **GitHub Pages** - Free static site hosting (see instructions below)
- **Netlify** - Drag-and-drop deployment (www.netlify.com)
- **Vercel** - Easy deployment (www.vercel.com)
- **Firebase Hosting** - Google's free hosting (firebase.google.com)
- **000webhost** - Free web hosting (www.000webhost.com)

### 🐙 GitHub Pages Deployment
1. Create a new repository on GitHub named `your-username.github.io` (for user/organization pages) or any name if using a project page.
2. Push all files to the `main` branch of the repository.
3. If hosting a project page, enable GitHub Pages in the repository settings and select the `gh-pages` branch or the `main` branch root.
4. For automatic deployments, a GitHub Action is included at `.github/workflows/gh-pages.yml` which publishes the repository contents on every push to `main`.
5. Your site will be available at `https://your-username.github.io/` (user page) or `https://your-username.github.io/repository-name/` (project page).

  - Update the `homepage` field in `package.json` if using npm tools or set the repository name appropriately.
  - Ensure that the `index.html` file is at the root of the published directory.

"
#### Self-Hosted:
- Any web server (Apache, Nginx, etc.)
- Node.js simple server

#### Quick Node.js Server (for testing):
```bash
# Install http-server globally
npm install -g http-server

# Navigate to website folder and run
http-server

# Website will be available at http://localhost:8080
```

## 🎨 Customization

### Colors
Edit the `:root` variables in `styles.css`:
```css
:root {
    --primary-color: #003d82;      /* Dark Blue */
    --secondary-color: #c41e3a;    /* Red */
    --accent-color: #f5f5f5;       /* Light Gray */
}
```

### Text Content
Edit the text in `index.html` sections:
- Change "Department of Homeland Security" to your department name
- Modify division names and descriptions
- Update contact information
- Add your Discord server link

### Divisions
Add or modify divisions in the divisions section:
- Change emoji icons
- Update titles and descriptions
- Can add more divisions by duplicating the `division-card` div

### Form Handling
Currently, the form shows a confirmation alert. To actually collect applications:
1. Use a backend service (NodeJS, PHP, etc.)
2. Use third-party form services like Formspree, Basin, or Firebase
3. Example with Formspree:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST" class="application-form">
       <!-- Keep the form fields as is -->
   </form>
   ```

## 📧 Form Submission Setup

### Option 1: Formspree (Easiest)
1. Go to https://formspree.io
2. Sign up and create a new form
3. Copy your form ID (e.g., `f/abc123def456`)
4. Update the form action in `index.html` line with:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST" class="application-form">
   ```

### Option 2: Discord Webhook
Modify `script.js` to send data to a Discord webhook:
```javascript
const webhookURL = 'YOUR_DISCORD_WEBHOOK_URL';
fetch(webhookURL, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
        content: `New Application:\nName: ${name}\nDiscord: ${discord}\nPosition: ${position}`
    })
});
```

## 📱 Responsive Design

The website is fully responsive and optimized for:
- Desktop (1200px+)
- Tablets (768px - 1199px)
- Mobile (480px - 767px)
- Small Mobile (below 480px)

## 🔧 Browser Support

- Chrome/Brave (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## 📝 Navigation Menu Items

Currently includes:
- **Home** - Hero section
- **About** - Mission and stats
- **Divisions** - Department overview
- **Join Us** - Recruitment section
- **Contact** - Contact information

## 🛠️ Future Enhancements

Possible additions:
- Photo gallery of department activities
- Blog/News section
- Training materials page
- Officer directory
- Event calendar
- Live chat support
- Staff/Leadership page

## 💡 Tips for FiveM Integration

1. Host the website on a dedicated domain or subdomain
2. Link to it from your FiveM server Discord
3. Embed a Discord bot that alerts about recruitment
4. Create a Discord role for DHS members
5. Link applications to a Discord channel webhook
6. Update the website regularly with server news

## 📞 Support & Customization

To customize further:
- Modify colors in `styles.css`
- Add more divisions/sections in `index.html`
- Enhance animations in `script.js`
- Add background images to sections
- Include team member profiles
- Add statistics and achievements

## ⚖️ Legal Note

This is a fanmade website for roleplay purposes on FiveM servers. Not affiliated with the actual Department of Homeland Security.

---

**Created for FiveM Roleplay Servers**  
Last Updated: March 2026
