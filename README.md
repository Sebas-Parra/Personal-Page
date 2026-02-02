# Portfolio Landing Page

Modern and responsive portfolio website with modular CSS architecture.

## 📁 Project Structure

```
LandingPage/
├── assets/
│   └── img/
│       └── MyPhoto.jpeg
├── css/
│   ├── styles.css          # Main CSS file (imports all modules)
│   ├── variables.css       # CSS variables and reset
│   ├── layout.css          # Layout and utilities
│   ├── components.css      # Reusable components
│   ├── navigation.css      # Navigation bar styles
│   ├── hero.css           # Hero section styles
│   ├── pages.css          # Page-specific styles
│   ├── footer.css         # Footer styles
│   └── responsive.css     # Responsive design
├── html/
│   ├── index.html         # Home page
│   ├── skills.html        # Skills page
│   ├── projects.html      # Projects page
│   └── contacts.html      # Contact page
└── js/                    # JavaScript files (empty for now)
```

## 🎨 CSS Architecture

The CSS is organized in a modular structure for better maintainability:

### 1. **variables.css**
- CSS custom properties (colors, spacing, shadows)
- Global reset styles
- Base typography

### 2. **layout.css**
- Container and section layouts
- Utility classes
- Grid systems

### 3. **components.css**
- Reusable UI components (cards, buttons, badges)
- Chips and tags
- Lists and text utilities

### 4. **navigation.css**
- Header and navigation bar
- Mobile hamburger menu
- Active link states

### 5. **hero.css**
- Hero section layout
- Profile photo styles
- Call-to-action buttons

### 6. **pages.css**
- Skills page grid
- Projects card layout
- Contact form styles

### 7. **footer.css**
- Footer layout and styling

### 8. **responsive.css**
- Mobile breakpoints
- Tablet layouts
- Desktop optimizations

## 🚀 Features

- ✅ Fully responsive design
- ✅ Modern gradient backgrounds
- ✅ Smooth transitions and animations
- ✅ Mobile-first approach
- ✅ Modular and maintainable CSS
- ✅ Glassmorphism effects
- ✅ Clean typography

## 🎯 Color Scheme

- **Primary Accent**: `#7c5cff` (Purple)
- **Secondary Accent**: `#24d3ee` (Cyan)
- **Background**: Dark gradients
- **Text**: High contrast white with opacity variants

## 📱 Responsive Breakpoints

- **Mobile**: < 600px
- **Tablet**: 600px - 920px
- **Desktop**: > 920px

## 🛠️ Customization

To customize the design, edit the CSS variables in `variables.css`:

```css
:root {
  --accent: #7c5cff;      /* Primary color */
  --accent2: #24d3ee;     /* Secondary color */
  --radius: 18px;         /* Border radius */
  --container: 1120px;    /* Max container width */
}
```

## 📄 License

Personal portfolio project © 2026 Sebastián Parra
# Personal-Page
