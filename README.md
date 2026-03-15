# Playing Cards Layout Project

## Description
This project is a simple web page that visually represents a set of playing cards using HTML and CSS. The cards are structured using nested `<div>` elements and styled to resemble traditional playing cards. The layout uses CSS Flexbox to organize the cards and control their positioning on the page.

The project serves as a practice exercise for building structured layouts and applying styling techniques in web development.

## Technologies Used
- HTML5
- CSS3
- Flexbox

## Project Structure

### HTML Structure
The HTML document follows a standard structure that includes a `<head>` and `<body>` section.

The **head section** defines:
- Character encoding (`UTF-8`)
- Responsive viewport settings
- The page title
- A link to the external stylesheet (`styles.css`)

The **body section** contains a `<main>` element with the ID `playing-cards`, which serves as the main container for all the cards displayed on the page.

### Card Layout
Each playing card is represented by a `<div>` element with the class `card`. Inside each card, the content is divided into three sections:

- **Left Section (`left`)**
  Displays the card value and suit in the top-left corner.

- **Middle Section (`middle`)**
  Contains the suit symbols representing the card's value. The symbols are arranged vertically using Flexbox.

- **Right Section (`right`)**
  Displays the suit and value again, typically positioned in the bottom-right corner.

Some elements use the class `flipped`, which rotates the content using a CSS transform so that the bottom values appear inverted, similar to real playing cards.

## CSS Styling

### Page Background
The page uses a dark blue background color to create contrast with the white cards. The `min-height: 100vh` property ensures that the background fills the entire viewport height.

### Card Container
The `#playing-cards` container uses Flexbox to arrange the cards horizontally.

Key properties include:
- `display: flex`
- `flex-direction: row`
- `flex-wrap: wrap`
- `justify-content: center`
- `gap` to control spacing between cards

This configuration allows the cards to remain centered and wrap onto new rows if the screen width becomes smaller.

### Card Design
Each card is styled to resemble a physical playing card using:

- A white background
- Rounded corners
- A thin black border
- A subtle box shadow
- Fixed width and height
- Internal padding

The `box-sizing: border-box` property ensures that padding and borders are included in the element's total width and height.

### Section Alignment
Each section of the card is positioned using `align-self`:

- `.left` aligns to the top of the card
- `.middle` aligns to the center and uses a vertical Flexbox layout
- `.right` aligns to the bottom of the card

### Flipped Elements
The `.flipped` class rotates elements 180 degrees using the `transform` property. This effect replicates the mirrored numbers and symbols found on real playing cards.

## Purpose
The objective of this project is to practice:

- Structuring HTML layouts with nested elements
- Styling components using CSS
- Applying Flexbox for layout control
- Using transforms for visual effects

## Possible Improvements
Future improvements may include:

- Adding more card values and suits
- Generating cards dynamically with JavaScript
- Improving responsiveness for smaller screens
- Enhancing visual details to better simulate real playing cards