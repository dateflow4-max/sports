# VICTORY SPORTS HUB UG 🎯⚽

> Premium Sports Equipment & Custom Jerseys in Kampala

[![Rating](https://img.shields.io/badge/Google-5.0%20⭐-green)](https://g.page/)
[![Location](https://img.shields.io/badge/Location-Kampala%2C%20Uganda-blue)](https://maps.app.goo.gl/)
[![Status](https://img.shields.io/badge/Status-Live-success)](https://github.com/dateflow4-max/sports)

## 🏪 About

**VICTORY SPORTS HUB UG** is Kampala's premier sports equipment store located at Arua Park Plaza, Ben Kiwanuka Street. We specialize in:

- ⚽ **Soccer Equipment** - Balls, boots, goalkeeper gloves, training gear
- 🏀 **Basketball Gear** - Official basketballs, shoes, uniforms
- 👕 **Custom Jerseys** - Team kits with custom names, numbers & logos
- 🏃 **Running & Athletics** - Shoes, track spikes, athletic wear
- 🤾 **Team Sports** - Volleyball, handball, netball equipment

### Contact Information

- 📍 **Location**: Arua Park Plaza, Ben Kiwanuka Street, A2-144, Kampala
- 📞 **Phone**: 0744 899208
- 💬 **WhatsApp**: [Chat with us](https://wa.me/256744899208)
- ⭐ **Rating**: 5.0/5.0 on Google Maps
- 🕐 **Hours**: Monday-Saturday 8:00 AM - 7:00 PM (Closed Sundays)

---

## 🎨 Website Features

### Core Features

✅ **Interactive Product Catalog**
- Smooth horizontal scrolling product cards
- Hover effects with quick product info
- Click to open detailed product modal with image gallery

✅ **Product Magnification Modal**
- Full-screen product view with backdrop blur
- Multiple image gallery with thumbnails
- Size/color selection
- Quantity controls
- Add to cart & WhatsApp ordering

✅ **Smart Search**
- Fuzzy matching algorithm finds products even with typos
- Real-time search suggestions
- Category and keyword search
- Live dropdown results

✅ **Video Background**
- Scroll-synchronized video playback
- Smooth scrubbing effect as you scroll
- Performance optimized

✅ **3D Soccer Ball Animation**
- Animated soccer ball flies across screen periodically
- 3D rotation effect with realistic shadows
- Non-intrusive and fun

✅ **WhatsApp Integration**
- Direct contact buttons
- Pre-filled message templates for inquiries
- Quick order functionality

✅ **AI Product Chat**
- Interactive chatbot for product inquiries
- Answers questions about prices, delivery, custom jerseys
- 24/7 automated assistance

✅ **Google Maps Integration**
- Embedded store location map
- Direct "Get Directions" link
- Shows Kampala location clearly

✅ **Responsive Design**
- Mobile-first approach
- Touch-optimized interactions
- Works perfectly on all devices

---

## 🛠️ Technical Stack

### Frontend
- **Pure HTML5/CSS3/JavaScript** (No frameworks - maximum performance)
- **Glass Morphism UI** - Modern, beautiful design
- **CSS Grid & Flexbox** - Responsive layouts
- **Canvas & Video API** - Background animations
- **Intersection Observer** - Scroll-triggered animations
- **Custom Scroll Engine** - Smooth, physics-based scrolling

### Design System
- **Fonts**: Instrument Serif (headings), Manrope (body)
- **Color Palette**:
  - Green: `#2b8a3e` (Primary - Sports energy)
  - Blue: `#1971c2` (Secondary - Trust)
  - Orange: `#e8590c` (Accent - Urgency)
  - Yellow: `#ffd23f` (Highlight - Energy)
- **Glass Effect**: Backdrop blur with semi-transparent overlays
- **Smooth Animations**: Cubic bezier easing for natural motion

### Performance
- ⚡ **Zero Dependencies** - No external libraries needed
- 🚀 **Fast Load Time** - Optimized assets and code
- 📱 **Mobile Optimized** - Touch-friendly interactions
- ♿ **Accessible** - Semantic HTML and ARIA labels

---

## 📂 Project Structure

```
sports/
├── index.html                          # Main website file
├── README.md                           # This file
├── From Klickpin.com-*.mp4            # Background video assets
└── Church Foundation Site Skeleton.html # Original template (reference)
```

---

## 🚀 Getting Started

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/dateflow4-max/sports.git
   cd sports
   ```

2. **Open in browser**
   ```bash
   # Simply open index.html in your browser
   # Or use a local server:
   python -m http.server 8000
   # Then visit: http://localhost:8000
   ```

3. **Edit & Customize**
   - All code is in `index.html` (single file)
   - Edit the `PRODUCTS` array to add/modify products
   - Edit the `MODS` array to change module cards
   - Update contact info in the HTML

### Deployment

#### Option 1: GitHub Pages
```bash
# Push to main branch
git add .
git commit -m "Initial commit"
git push origin main

# Enable GitHub Pages in repo settings
# Select "main" branch as source
# Your site will be live at: https://dateflow4-max.github.io/sports/
```

#### Option 2: Netlify
1. Connect your GitHub repo to Netlify
2. Set build command: (none needed)
3. Set publish directory: `/`
4. Deploy!

#### Option 3: Custom Hosting
- Upload `index.html` and video files to your web host
- Ensure video file path is correct in the code
- Configure SSL for HTTPS

---

## 🎨 Customization Guide

### Adding Products

Edit the `PRODUCTS` array in `index.html`:

```javascript
const PRODUCTS = [
  {
    id: 9,                              // Unique ID
    name: 'Your Product Name',
    category: 'soccer',                 // Category for filtering
    price: 50000,                       // Price in UGX
    description: 'Product description',
    keywords: ['keyword1', 'keyword2'], // For search
    images: ['image1.jpg', 'image2.jpg'],
    colors: ['Red', 'Blue'],
    sizes: ['S', 'M', 'L']
  },
  // ... more products
];
```

### Changing Colors

Update CSS variables in the `:root` section:

```css
:root {
  --sport-green: #2b8a3e;  /* Primary color */
  --sport-blue: #1971c2;   /* Secondary color */
  --sport-orange: #e8590c; /* Accent color */
  --sport-yellow: #ffd23f; /* Highlight color */
}
```

### Modifying Contact Info

Search for and replace:
- Phone number: `0744 899208`
- WhatsApp: `256744899208`
- Address: `Arua Park Plaza, Ben Kiwanuka Street, A2-144, Kampala`

### Changing Video Background

Replace the filename in JavaScript:

```javascript
const VIDEO_SRC = 'your-video-file.mp4';
```

---

## 🎯 Features Roadmap

### Phase 1: ✅ Completed
- [x] Responsive design with glass morphism
- [x] Product catalog with categories
- [x] Search functionality
- [x] Product modal with gallery
- [x] WhatsApp integration
- [x] AI chatbot
- [x] Google Maps integration
- [x] 3D soccer ball animation
- [x] Video background

### Phase 2: 🚧 In Progress
- [ ] Shopping cart functionality
- [ ] User authentication
- [ ] Order history
- [ ] Payment integration (Mobile Money, Cards)
- [ ] Admin dashboard

### Phase 3: 🔮 Planned
- [ ] Product reviews & ratings
- [ ] Wishlist feature
- [ ] Social media integration
- [ ] Email notifications
- [ ] Multi-language support (English, Luganda)
- [ ] Dark mode

---

## 📱 Browser Support

| Browser | Version | Status |
|---------|---------|--------|
| Chrome  | 90+     | ✅ Full Support |
| Firefox | 88+     | ✅ Full Support |
| Safari  | 14+     | ✅ Full Support |
| Edge    | 90+     | ✅ Full Support |
| Mobile Safari | 14+ | ✅ Full Support |
| Chrome Mobile | 90+ | ✅ Full Support |

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is proprietary and confidential.
© 2026 Victory Sports Hub UG. All rights reserved.

---

## 📞 Support

Need help? Contact us:

- 📧 Email: info@victorysportshubug.com
- 💬 WhatsApp: [0744 899208](https://wa.me/256744899208)
- 📍 Visit: Arua Park Plaza, Ben Kiwanuka Street, Kampala

---

## 🙏 Acknowledgments

- Design inspiration: Modern glass morphism trends
- Fonts: Google Fonts (Instrument Serif, Manrope)
- Icons: Custom SVG icons
- Video: Background video assets

---

<div align="center">

**Made with ❤️ in Kampala, Uganda**

⚽ 🏀 👕 🏃 🏆

[Visit Store](https://wa.me/256744899208) • [Get Directions](https://maps.app.goo.gl/) • [Contact Us](https://wa.me/256744899208)

</div>
