# LUXE Restaurant Website

A professional, mobile-responsive restaurant website designed to showcase fine dining, venue rental, catering services, and drive customer enquiries through strategic lead capture forms.

---

## 📋 Project Overview

This website serves dual purposes:
1. **Walk-in Customer Acquisition** - Showcase menu, location, and dining experience
2. **Event & Catering Leads** - Drive venue rental, group bookings, and catering enquiries

---

## 🌟 Key Features

### Design
- ✅ Mobile-first responsive design
- ✅ Image-led visual storytelling
- ✅ Elegant color scheme (browns, golds, sophisticated tones)
- ✅ Professional typography (Playfair Display + Poppins)
- ✅ Smooth animations and transitions
- ✅ Accessibility compliant (WCAG 2.1 AA)

### Functionality
- ✅ Multi-page website (6 pages)
- ✅ Multiple lead capture forms
- ✅ Form validation (email, phone, required fields)
- ✅ Mobile menu navigation
- ✅ Smooth scrolling
- ✅ Contact forms with notification system
- ✅ Event booking system
- ✅ SEO-friendly structure

### Pages Included
1. **Home** - Hero section, services overview, venue showcase
2. **About Us** - Company story, values, team profiles
3. **Our Venue** - Detailed venue info, gallery, amenities
4. **Our Menu** - Complete menu with pricing
5. **Catering & Events** - Event types, booking form
6. **Contact Us** - Contact info, inquiry form, map, FAQ

---

## 📁 File Structure

```
luxe-restaurant/
├── index.html              # Homepage
├── about.html             # About Us page
├── venue.html             # Our Venue page
├── menu.html              # Our Menu page
├── catering.html          # Catering & Events page
├── contact.html           # Contact Us page
├── styles.css             # Main stylesheet
├── script.js              # JavaScript functionality
├── README.md              # This file
├── PROJECT_QUOTATION.md   # Detailed project quotation
└── images/                # Image directory (add your photos here)
```

---

## 🚀 Getting Started

### Option 1: View Locally
1. Download all files to a folder
2. Open `index.html` in a web browser
3. Navigate through the site using the menu

### Option 2: Deploy to Web Hosting
1. Upload all files to your web hosting via FTP/cPanel
2. Ensure files are in the public_html or www directory
3. Access via your domain name

### Option 3: WordPress Integration
See PROJECT_QUOTATION.md for WordPress CMS setup details

---

## 🎨 Customization Guide

### Updating Colors
Edit `styles.css` at the top (CSS Variables):
```css
:root {
    --primary-color: #8B4513;    /* Main brown color */
    --secondary-color: #D4AF37;  /* Gold accent */
    --dark-color: #1a1a1a;       /* Dark backgrounds */
    --light-color: #f8f9fa;      /* Light backgrounds */
}
```

### Adding Real Images
Replace placeholder images in the HTML files:
1. Save your images in the `images/` folder
2. Update image sources in HTML files
3. Example: Change `<div class="placeholder-image">` to `<img src="images/your-photo.jpg">`

### Updating Contact Information
Search for and replace these placeholders in all files:
- **Address:** "123 Gourmet Street, City, State 12345"
- **Phone:** "(555) 123-4567"
- **Email:** "info@luxerestaurant.com"
- **Hours:** Update in footer sections

### Updating Menu Items
Edit `menu.html`:
- Find the `.menu-item` sections
- Update dish names, descriptions, and prices
- Add or remove items as needed

---

## 📱 Responsive Breakpoints

The website is optimized for:
- **Mobile:** 320px - 768px
- **Tablet:** 768px - 1024px
- **Desktop:** 1024px and above

---

## 📧 Form Configuration

### Current Setup
Forms display client-side notifications but don't submit to a server.

### To Make Forms Functional:

#### Option 1: Email Service (Formspree)
1. Sign up at [formspree.io](https://formspree.io)
2. Add to your form tag:
```html
<form action="https://formspree.io/f/YOUR_ID" method="POST">
```

#### Option 2: WordPress Contact Form 7
- Install Contact Form 7 plugin
- Create forms and embed shortcodes

#### Option 3: Custom PHP Handler
Create `submit-form.php`:
```php
<?php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = $_POST['firstName'] . ' ' . $_POST['lastName'];
    $email = $_POST['email'];
    $message = $_POST['message'];

    $to = "info@luxerestaurant.com";
    $subject = "Website Inquiry from " . $name;

    mail($to, $subject, $message, "From: " . $email);
}
?>
```

Update form action:
```html
<form action="submit-form.php" method="POST">
```

---

## 🔧 Technical Requirements

### Minimum Hosting Requirements
- **Web Server:** Apache or Nginx
- **PHP:** 7.4+ (if using forms)
- **Storage:** 100MB minimum
- **Bandwidth:** 1GB/month minimum
- **SSL Certificate:** Required for secure forms

### Recommended Hosting Providers
- **Budget:** Bluehost, HostGator ($3-5/month)
- **Mid-Range:** SiteGround, A2 Hosting ($6-12/month)
- **Premium:** WP Engine, Kinsta ($15-30/month)

---

## 🔐 Security Best Practices

1. **SSL Certificate** - Always use HTTPS
2. **Form Validation** - Already implemented client-side
3. **Server-Side Validation** - Add when implementing PHP forms
4. **Regular Backups** - Weekly recommended
5. **Keep Software Updated** - If using WordPress
6. **Strong Passwords** - For hosting and CMS access
7. **Spam Protection** - Consider adding reCAPTCHA to forms

---

## ⚡ Performance Optimization

### Already Implemented
- Minimal external dependencies
- Efficient CSS (no frameworks)
- Optimized JavaScript
- Mobile-first approach

### Additional Recommendations
1. **Image Optimization**
   - Use WebP format when possible
   - Compress images (TinyPNG, ImageOptim)
   - Recommended max file size: 200KB per image
   - Use lazy loading for below-fold images

2. **Caching**
   - Enable browser caching in .htaccess
   - Use CDN for static assets
   - Implement gzip compression

3. **Minification**
   - Minify CSS and JavaScript for production
   - Tools: UglifyJS, CSSNano

---

## 📊 Analytics Setup

### Google Analytics 4
1. Create GA4 property at [analytics.google.com](https://analytics.google.com)
2. Get your Measurement ID (G-XXXXXXXXXX)
3. Add before closing `</head>` tag in all HTML files:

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

### Goals to Track
- Form submissions
- Phone number clicks
- Menu downloads (if added)
- Social media clicks
- Email link clicks

---

## 🎯 SEO Checklist

### Completed
- ✅ Semantic HTML structure
- ✅ Descriptive page titles
- ✅ Meta viewport tags
- ✅ Alt text placeholders for images

### To Complete Before Launch
- [ ] Add unique meta descriptions to each page
- [ ] Fill in all alt text for images
- [ ] Create XML sitemap
- [ ] Submit to Google Search Console
- [ ] Create robots.txt file
- [ ] Set up Google My Business
- [ ] Get listed on review sites (Yelp, TripAdvisor)
- [ ] Build local citations

### Sample Meta Tags to Add
```html
<meta name="description" content="Luxe Restaurant offers fine dining, venue rental, and catering services in [City]. Book your table or event today!">
<meta name="keywords" content="fine dining, restaurant, venue rental, catering, [City] restaurant">
<meta property="og:title" content="Luxe Restaurant - Fine Dining & Events">
<meta property="og:description" content="Experience exceptional cuisine and elegant event spaces">
<meta property="og:image" content="https://yoursite.com/images/hero.jpg">
```

---

## 🛠️ Maintenance Checklist

### Daily
- Monitor form submissions
- Check website uptime

### Weekly
- Review analytics
- Check for broken links
- Test contact forms
- Backup website files

### Monthly
- Update menu/pricing if changed
- Review and respond to inquiries
- Check page load speed
- Update blog (if added)

### Quarterly
- Refresh photos
- Update seasonal content
- Review SEO performance
- Test on new devices/browsers

---

## 🐛 Troubleshooting

### Forms Not Working
- Check browser console for errors
- Verify form action URL is correct
- Test with different email addresses
- Check spam folder for notifications

### Mobile Menu Not Opening
- Verify JavaScript file is loading
- Check browser console for errors
- Clear browser cache

### Images Not Displaying
- Check file paths are correct
- Verify images exist in images folder
- Check file name capitalization (case-sensitive on Linux servers)

### Layout Issues on Mobile
- Test on actual devices, not just browser resize
- Clear cache and hard refresh
- Check viewport meta tag is present

---

## 📞 Support & Documentation

### Resources
- **HTML Reference:** [MDN Web Docs](https://developer.mozilla.org)
- **CSS Guide:** [CSS-Tricks](https://css-tricks.com)
- **JavaScript Help:** [JavaScript.info](https://javascript.info)
- **WordPress:** [WordPress.org](https://wordpress.org/support)

### Getting Help
For technical support or questions about this project:
1. Check PROJECT_QUOTATION.md for package details
2. Review this README thoroughly
3. Contact: support@webdev.com

---

## 📝 License & Usage

### Client Ownership
Upon final payment, client owns:
- All HTML, CSS, and JavaScript code
- Design and layout
- Content provided by client

### Developer Rights
- Right to use in portfolio
- Cannot resell as template
- Cannot redistribute code

---

## 🎉 Launch Checklist

Before going live, complete these steps:

- [ ] Replace all placeholder images with real photos
- [ ] Update all contact information
- [ ] Configure form submission (email or database)
- [ ] Add Google Analytics
- [ ] Install SSL certificate
- [ ] Test all forms on live server
- [ ] Test on mobile devices
- [ ] Check all links work
- [ ] Proofread all content
- [ ] Set up 404 error page
- [ ] Create email accounts (info@, events@)
- [ ] Submit sitemap to Google
- [ ] Set up Google My Business
- [ ] Test website speed
- [ ] Cross-browser testing
- [ ] Set up backups
- [ ] Configure email notifications
- [ ] Create social media profiles
- [ ] Add social media links to website

---

## 🔮 Future Enhancements

Consider adding these features later:

### Phase 2 Features
- Online reservation system integration
- Blog for content marketing
- Customer reviews/testimonials section
- Email newsletter signup
- Social media feed integration
- Image gallery with lightbox

### Phase 3 Features
- Online ordering system
- Gift card sales
- Loyalty program
- Member login area
- Multi-language support
- Live chat support
- Virtual tour of venue

### Marketing Integration
- Email marketing automation
- Facebook Pixel tracking
- Instagram feed display
- Online menu ordering
- Table reservation widget

---

## 📈 Success Metrics

Track these KPIs monthly:

### Traffic
- Unique visitors
- Page views
- Bounce rate
- Average session duration

### Conversions
- Form submissions
- Phone calls
- Direction requests
- Social follows

### Engagement
- Most visited pages
- Mobile vs desktop split
- Peak traffic times
- Popular menu items viewed

**Target Goals (Month 3):**
- 2,000+ monthly visitors
- 50+ enquiries/month
- <40% bounce rate
- 3+ min average session

---

## 💡 Tips for Success

1. **Photography is Key**
   - Invest in professional food photography
   - Show the venue in its best light
   - Include photos of happy customers (with permission)

2. **Keep Content Fresh**
   - Update menu seasonally
   - Add special events
   - Share news and updates

3. **Respond Quickly**
   - Check forms daily
   - Respond to inquiries within 24 hours
   - Have auto-response set up

4. **Promote the Website**
   - Include URL on all marketing materials
   - Add to Google My Business
   - Share on social media
   - Include in email signatures

5. **Monitor Performance**
   - Review analytics monthly
   - Track which pages drive conversions
   - A/B test different call-to-action buttons
   - Continuously improve based on data

---

## 🙏 Thank You

Thank you for choosing our web development services! We're excited to help Luxe Restaurant establish a strong online presence and drive more customers through your doors.

For questions, support, or to discuss next steps, please contact us.

**Happy Launching! 🚀**

---

*Last Updated: January 2, 2026*
*Version: 1.0*
