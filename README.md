# Responsive Shoe Card Design

A modern, responsive product card design for a shoe store, featuring multiple color themes and interactive 3D hover effects.

![Project Preview](preview.png)
> *Note: Take a screenshot of your project and save it as `preview.png` in this folder to see it here.*

## Features

- **Interactive Hover Effects**:
  - Circle-to-card expansion animation.
  - "Pop-out" 3D shoe effect (shoe overlaps the card boundary).
  - Smooth transitions for content visibility.
- **Multiple Color Variants**:
  - **Classic Enhanced**: Elegant White & Brown combination.
  - **Neon Dark**: High-contrast Dark Mode with Neon Green accents.
  - **Blue Edition**: Fresh Blue Gradient design.
- **Fully Responsive**:
  - Adapts seamlessly to Desktop, Tablet, and Mobile screens.
  - Flexbox grid layout for optimal alignment.

## Project Structure

- `index.html`: Main HTML structure containing the three variant cards.
- `style.css`: All styling, animations, themes, and responsive media queries.

## How to Use

1. Open `index.html` in any modern web browser.
2. Hover over the cards to see the animations in action.
3. Resize the browser window to test the responsive layout.

## Technologies Used

- HTML5 (SVG for graphics)
- CSS3 (Flexbox, Grid, CSS Variables, Transitions)
- Google Fonts (Poppins)

## Customization

To add more themes, duplicate the `.theme-classic` block in `style.css` and change the colors:

```css
/* Example Custom Theme */
.theme-custom .container-image { background: #your-color; }
.theme-custom .detail p { color: #your-accent; }
.theme-custom .fil-shoes1 { fill: #your-accent; }
```
