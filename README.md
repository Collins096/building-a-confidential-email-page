# Classified Document UI

A simple HTML and CSS project that simulates a **classified government document** with blurred and redacted information.

## Features

- Confidential and Top Secret stamps
- Blurred sensitive information using CSS `filter: blur()`
- Rotated security stamps using `transform`
- Typewriter-style dossier aesthetic using `Courier New`
- Centered layout with a paper-like document design

## Technologies Used

- HTML5
- CSS3

## Project Structure
  project-folder
│
├── index.html
├── styles.css
└── README.md


## How It Works

Sensitive information is hidden using a CSS blur filter.

Example:

```css
.blurred {
  filter: blur(3px);
  background-color: #1a1a1a;
  color: transparent;
}

Security labels like CONFIDENTIAL and TOP SECRET are styled using rotation transforms.

transform: rotate(-10deg);
Screenshot
(Optional: Add a screenshot later)

Learning Goals
This project demonstrates:

CSS filters

CSS transforms

layout styling

creating visual effects with CSS

Author
Collins Mwangi Nyanchiri

Software Engineering Graduate