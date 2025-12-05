# Crunchy Kettle Corn - Development Guide

## Getting Started

This project uses Tailwind CSS with Daisy UI for styling.

### Prerequisites
- Node.js installed on your system

### Development Setup

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Build CSS (one-time):**
   ```bash
   npm run build-css
   ```
   or
   ```bash
   npx tailwindcss -i ./src/input.css -o ./src/output.css
   ```

3. **Watch for changes during development:**
   ```bash
   npm run dev
   ```
   This will watch for changes and rebuild CSS automatically.

4. **Open the website:**
   Simply open `index.html` in your browser.

## Features Used

### Tailwind CSS
- Responsive design utilities
- Spacing and layout classes
- Typography utilities
- Color system

### Daisy UI Components
- **Navigation:** Responsive navbar with dropdown menu
- **Hero:** Eye-catching hero section
- **Cards:** Content cards for story and contact sections
- **Forms:** Beautiful form components with proper styling
- **Buttons:** Various button styles and sizes
- **Alerts:** Info and success alert components
- **Badges:** Decorative badges
- **Avatars:** Icon placeholders
- **Footer:** Centered footer with social links

### Current Theme
Using the "autumn" theme which provides warm, cozy colors perfect for a kettle corn business.

## Customization

### Changing Themes
Edit the `data-theme` attribute in the `<html>` tag. Available themes include:
- light, dark, cupcake, bumblebee, emerald, corporate
- synthwave, retro, cyberpunk, valentine, halloween
- garden, forest, aqua, lofi, pastel, fantasy
- wireframe, black, luxury, dracula, cmyk
- autumn, business, acid, lemonade, night, coffee, winter

### Adding Custom Styles
- Add custom CSS to `src/input.css`
- Modify `tailwind.config.js` for theme customization
- Use Tailwind's utility classes directly in HTML

## File Structure
```
├── index.html          # Main HTML file
├── package.json        # Node.js dependencies
├── tailwind.config.js  # Tailwind configuration
└── src/
    ├── input.css       # Source CSS file
    ├── output.css      # Generated CSS (don't edit)
    └── img/           # Images directory
```