# LUXE Restaurant Website - Quick Start Guide

**Last Updated:** January 2, 2026
**Version:** 1.0

---

## 🚀 Quick Launch Checklist

### Before Launch (Essential)
- [ ] Replace placeholder images with real restaurant photos
- [ ] Update contact information (phone, email, address)
- [ ] Configure form submissions (see options below)
- [ ] Test all links and forms
- [ ] Add Google Analytics code
- [ ] Set up SSL certificate (HTTPS)

### Nice to Have
- [ ] Professional photography session
- [ ] Google My Business setup
- [ ] Social media profiles created
- [ ] Email accounts created (info@, events@)

---

## 📞 Update Contact Information

Search and replace these in **ALL** HTML files:

| Placeholder | Replace With |
|-------------|--------------|
| 123 Gourmet Street, City, State 12345 | Your actual address |
| (555) 123-4567 | Your phone number |
| info@luxerestaurant.com | Your email |
| Mon-Thu: 5:00 PM - 10:00 PM | Your actual hours |

**Files to update:** index.html, about.html, venue.html, menu.html, catering.html, contact.html

---

## 📧 Make Forms Work (Choose One)

### Option 1: Formspree (Easiest - No Coding)
1. Go to [formspree.io](https://formspree.io)
2. Sign up (free for 50 submissions/month)
3. Create a form and get your endpoint
4. In each HTML file with a form, change:
   ```html
   <form id="contactForm">
   ```
   To:
   ```html
   <form action="https://formspree.io/f/YOUR_ID" method="POST">
   ```

### Option 2: Google Forms
1. Create form at [forms.google.com](https://forms.google.com)
2. Get embed code
3. Replace form sections in HTML

### Option 3: Email Service (Requires PHP)
Contact your web host to set up PHP mail functionality.

---

## 🖼️ Adding Your Images

### Image Specifications
- **Hero Images:** 1920x1080px (landscape)
- **Gallery Images:** 1200x800px
- **Team Photos:** 800x800px (square)
- **Food Photos:** 1200x900px
- **File Format:** JPG or WebP
- **Max File Size:** 200KB each (compress at [tinypng.com](https://tinypng.com))

### Where to Add Images
1. Create an `images` folder in your website directory
2. Save all photos there
3. In HTML files, replace:
   ```html
   <div class="placeholder-image" style="background: ...">
   ```
   With:
   ```html
   <img src="images/your-photo.jpg" alt="Description">
   ```

### Priority Images Needed
1. Restaurant exterior (hero section)
2. Interior dining room (venue page)
3. Food dishes (menu page, minimum 5-10)
4. Event space setup (catering page)
5. Chef/team photos (about page, optional)

---

## 🍽️ Update Your Menu

Edit `menu.html`:

1. Find this section:
   ```html
   <div class="menu-item">
       <div class="menu-item-content">
           <h4>Dish Name</h4>
           <p>Description here</p>
       </div>
       <div class="menu-item-price">$XX</div>
   </div>
   ```

2. Copy and paste for each menu item
3. Update dish names, descriptions, and prices

---

## 🌐 Upload to Web Hosting

### Step 1: Get Web Hosting
Choose a provider:
- **Bluehost** ($3-5/month) - beginner-friendly
- **SiteGround** ($6-12/month) - better performance
- **HostGator** ($3-6/month) - budget option

### Step 2: Upload Files
**Via cPanel File Manager:**
1. Login to cPanel
2. Go to File Manager
3. Navigate to `public_html` folder
4. Upload all website files
5. Ensure index.html is in the root

**Via FTP (FileZilla):**
1. Download [FileZilla](https://filezilla-project.org)
2. Get FTP credentials from your host
3. Connect and drag files to `public_html`

### Step 3: Test
Visit your domain: `http://yourdomain.com`

---

## 🔒 Set Up SSL Certificate (HTTPS)

Most hosts offer free SSL:

**cPanel:**
1. Go to Security → SSL/TLS Status
2. Click "Run AutoSSL"
3. Wait 10-15 minutes

**After SSL is active:**
1. Visit `https://yourdomain.com` (note the 's')
2. Force HTTPS by adding to .htaccess:
   ```
   RewriteEngine On
   RewriteCond %{HTTPS} off
   RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
   ```

---

## 📊 Add Google Analytics

1. Go to [analytics.google.com](https://analytics.google.com)
2. Create account and property
3. Get your Measurement ID (G-XXXXXXXXXX)
4. Add this code before `</head>` in **ALL** HTML files:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

Replace G-XXXXXXXXXX with your actual ID.

---

## 🗺️ Add Google Maps

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Enable Maps JavaScript API
3. Get API key
4. In `contact.html`, replace map placeholder with:

```html
<iframe
  src="https://www.google.com/maps/embed?pb=YOUR_EMBED_CODE"
  width="100%"
  height="400"
  style="border:0;"
  allowfullscreen=""
  loading="lazy">
</iframe>
```

Get embed code from [Google Maps](https://maps.google.com) → Share → Embed map

---

## 📱 Test Your Website

### Desktop Testing
Test in these browsers:
- [ ] Google Chrome
- [ ] Mozilla Firefox
- [ ] Microsoft Edge
- [ ] Safari (if on Mac)

### Mobile Testing
Test on:
- [ ] iPhone (Safari)
- [ ] Android phone (Chrome)
- [ ] Tablet (iPad or Android)

### What to Test
- [ ] All navigation links work
- [ ] Forms submit successfully
- [ ] Phone numbers are clickable on mobile
- [ ] Email links open email client
- [ ] Images load properly
- [ ] Menu is readable and formatted correctly
- [ ] Mobile menu opens and closes
- [ ] Page loads in under 3 seconds

---

## 🎯 SEO Essentials (Day 1)

### Google My Business
1. Go to [business.google.com](https://business.google.com)
2. Add your restaurant
3. Verify ownership
4. Add photos, hours, menu link

### Submit to Google
1. Go to [search.google.com/search-console](https://search.google.com/search-console)
2. Add your property
3. Submit your sitemap: `yourdomain.com/sitemap.xml`

### Create Sitemap
Create file `sitemap.xml` in root:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url><loc>https://yourdomain.com/</loc><priority>1.0</priority></url>
  <url><loc>https://yourdomain.com/about.html</loc><priority>0.8</priority></url>
  <url><loc>https://yourdomain.com/venue.html</loc><priority>0.8</priority></url>
  <url><loc>https://yourdomain.com/menu.html</loc><priority>0.9</priority></url>
  <url><loc>https://yourdomain.com/catering.html</loc><priority>0.9</priority></url>
  <url><loc>https://yourdomain.com/contact.html</loc><priority>0.7</priority></url>
</urlset>
```

---

## 🔧 Common Issues & Fixes

### Forms Not Sending
**Problem:** Form submits but no email received
**Fix:**
1. Check spam folder
2. Verify form action URL is correct
3. Use Formspree or contact hosting support

### Mobile Menu Not Working
**Problem:** Menu button doesn't open menu
**Fix:**
1. Clear browser cache
2. Check that script.js is loading (view page source)
3. Open browser console (F12) and check for errors

### Images Not Showing
**Problem:** Broken image icons appear
**Fix:**
1. Check file paths match exactly (case-sensitive)
2. Verify images uploaded to correct folder
3. Check image file extensions (.jpg not .JPG)

### Slow Loading
**Problem:** Pages take forever to load
**Fix:**
1. Compress images at [tinypng.com](https://tinypng.com)
2. Ensure images under 200KB each
3. Contact host about server speed

---

## 💰 Costs to Expect

### One-Time Costs
- Domain name: $15/year
- SSL certificate: Usually FREE with hosting
- Professional photos: $500-1,500 (optional)

### Monthly/Annual Costs
- Web hosting: $5-15/month
- Email hosting: $0-10/month (often included)
- Maintenance: $250/month (optional support package)

### Marketing Costs (Optional)
- Google Ads: $300-1,000/month
- Facebook Ads: $200-500/month
- SEO services: $500-2,000/month
- Photography refresh: $500/year

---

## 📅 First 30 Days Checklist

### Week 1: Launch
- [ ] Upload all files
- [ ] Set up SSL
- [ ] Configure forms
- [ ] Add real images
- [ ] Test thoroughly
- [ ] Go live!

### Week 2: Optimize
- [ ] Add Google Analytics
- [ ] Set up Google My Business
- [ ] Submit to Google Search Console
- [ ] Add to review sites (Yelp, TripAdvisor)
- [ ] Share on social media

### Week 3: Monitor
- [ ] Check form submissions daily
- [ ] Respond to all inquiries within 24 hours
- [ ] Review analytics
- [ ] Fix any reported issues

### Week 4: Promote
- [ ] Email announcement to existing customers
- [ ] Add URL to business cards
- [ ] Update social media bios
- [ ] Add to email signatures
- [ ] Print QR code for restaurant

---

## 📞 Need Help?

### Documentation
- Full details: `README.md`
- Pricing & timeline: `PROJECT_QUOTATION.md`

### Support Contacts
- Technical support: support@webdev.com
- Hosting questions: Contact your hosting provider
- Form issues: help@formspree.io (if using Formspree)

### Useful Resources
- [WordPress.org](https://wordpress.org) - If you upgrade to WordPress
- [Google Analytics Help](https://support.google.com/analytics)
- [Search Console Help](https://support.google.com/webmasters)

---

## ✅ Final Pre-Launch Checklist

Print this and check off before going live:

- [ ] All placeholder text replaced
- [ ] All images replaced with real photos
- [ ] Contact info updated everywhere
- [ ] Hours of operation correct
- [ ] Menu prices accurate
- [ ] Forms working and tested
- [ ] Email notifications received
- [ ] SSL certificate active (HTTPS)
- [ ] Google Analytics installed
- [ ] Tested on mobile phone
- [ ] Tested on tablet
- [ ] Tested on desktop
- [ ] All links working
- [ ] No spelling errors
- [ ] Phone numbers clickable on mobile
- [ ] Email links work
- [ ] Google My Business set up
- [ ] Backups configured

---

## 🎉 You're Ready to Launch!

Once all items are checked:
1. Take a deep breath
2. Visit your live website
3. Share the URL with friends/family for feedback
4. Announce on social media
5. Start getting bookings!

**Congratulations on your new website! 🚀**

---

*For detailed information, see README.md and PROJECT_QUOTATION.md*
