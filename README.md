# 🎬 My Movie List

> A vibrant, interactive movie tracking application built with **vanilla JavaScript, HTML, and CSS**. Track your watched movies, rate them, filter by genre, and manage your personal cinema collection with style.

![Movie List App](https://img.shields.io/badge/Status-Active%20Development-brightgreen?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-yellow?style=flat-square) ![HTML5](https://img.shields.io/badge/HTML5-Semantic-orange?style=flat-square) ![CSS3](https://img.shields.io/badge/CSS3-Modern-blue?style=flat-square)

---

## ✨ Features

### 📽️ Core Functionality
- **Add Movies** - Quickly add new movies with title, year, genre, and rating
- **Rate & Review** - Give movies a 1-5 star rating system
- **Watch Status** - Mark movies as "Watched" or "Unwatched"
- **Delete Movies** - Remove movies from your collection
- **Genre Tags** - Organize by Action, Drama, Comedy, Sci-Fi, Thriller, Animation, and more

### 🎨 User Experience
- **Responsive Grid Layout** - Auto-adapts from mobile to desktop (3-column grid on large screens)
- **Smooth Animations** - Cards fade in with spring animations on load and hover effects
- **Color-Coded Genres** - Each genre has its own vibrant background color for quick visual scanning
- **Live Statistics** - Real-time stats showing total movies, watched count, and unwatched count
- **Filter System** - Filter movies by genre with active state indicators (coming soon - Part 2)

### 🎭 Design Highlights
- **Playful Color Palette** - Pink, Mint, Lavender, Peach, Sky blue, and more
- **Retro-Modern Aesthetic** - Clean shadows and rounded corners with personality
- **Typography** - Fraunces serif for headings, Nunito sans-serif for body text
- **Accessible UI** - Clear visual feedback on interactions and hover states

---

## 🚀 Quick Start

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No dependencies or build tools required!

### Installation

```bash
# Clone the repository
git clone https://github.com/mianhasssan/my-movie-list.git

# Navigate to project directory
cd my-movie-list

# Open in browser (no build step needed!)
open index.html
# or simply drag index.html into your browser
```

That's it! No `npm install`, no webpack, no build process. Pure vanilla JavaScript. ⚡

---

## 📁 Project Structure

```
my-movie-list/
├── index.html          # Main HTML structure
├── index.css           # Complete styling with CSS variables
├── index.js            # JavaScript logic (array methods, DOM manipulation)
├── README.md           # This file
└── assets/
    └── fonts/          # Fraunces & Nunito fonts (if local)
```

---

## 🎯 Learning Path (Video Lecture Series)

This project is built across **3 JavaScript Core II video lectures**:

### **Part 1: Arrays & Objects** ✅ COMPLETED
- ✓ Define and explore movie objects
- ✓ Render cards to the page using `for...of` loops
- ✓ Template literals for dynamic HTML
- ✓ DOM manipulation with `appendChild()`

**Key Topics:**
```javascript
// For...of loop (modern)
for (const movie of movies) {
  const card = buildCard(movie);
  grid.appendChild(card);
}

// vs i++ loop (traditional)
for (let i = 0; i < movies.length; i++) {
  const card = buildCard(movies[i]);
  grid.appendChild(card);
}

// Array.map() for transformations
const genres = movies.map(movie => movie.genre);
```

### **Part 2: Destructuring, Spread, & Immutability** 🔄 IN PROGRESS
- Add new movies without mutating the original array
- Use spread operator (`...`) for array cloning
- Destructuring for cleaner variable assignment
- Event listener integration for form submission

**Preview:**
```javascript
// Add movie immutably
const newMovie = { id: 9, title: "New Movie", ... };
const updatedMovies = [...movies, newMovie];

// Delete movie immutably
const filtered = movies.filter(m => m.id !== movieId);
```

### **Part 3: Array Methods (map/filter/reduce)** 🎬 UPCOMING
- `filter()` for genre filtering
- `reduce()` for statistics calculations
- Toggle watch status dynamically
- Build interactive filter buttons
- Dynamic stats bar updates

**Preview:**
```javascript
// Filter by genre
const filtered = movies.filter(m => m.genre === "scifi");

// Count watched movies
const watchedCount = movies.reduce((sum, m) => 
  sum + (m.watched ? 1 : 0), 0);

// Toggle watched status
const updated = movies.map(m => 
  m.id === movieId ? {...m, watched: !m.watched} : m
);
```

---

## 💡 Code Examples

### Building a Movie Card
```javascript
function buildCard(movie) {
  const card = document.createElement("div");
  card.className = "movie-card";

  card.innerHTML = `
    <span class='genre-tag ${movie.genre}'>
      ${movie.genre.toUpperCase()}
    </span>
    <h3>${movie.title}</h3>
    <p class='year'>${movie.year}</p>
    <span class='stars'>${starsFromRating(movie.rating)}</span>
    <div class='card-footer'>
      <span class='watched-badge ${movie.watched ? "watched" : "not-watched"}'>
        ${movie.watched ? "WATCHED" : "UNWATCHED"}
      </span>
    </div>
  `;
  return card;
}
```

### Star Rating System
```javascript
function starsFromRating(rating) {
  return "★".repeat(rating) + "☆".repeat(5 - rating);
}

// Usage: starsFromRating(4) → "★★★★☆"
```

### Rendering the Grid
```javascript
function renderMovies(movieList) {
  const app = document.getElementById("app");
  app.innerHTML = "";

  const grid = document.createElement("div");
  grid.className = "movie-grid";

  for (const movie of movieList) {
    const card = buildCard(movie);
    grid.appendChild(card);
  }

  app.appendChild(grid);
}
```

---

## 🎨 Color Palette

| Color | CSS Variable | Usage |
|-------|-------------|-------|
| Pink | `--pink` | Action tags, primary accents |
| Mint | `--mint` | Animation tags, buttons |
| Lavender | `--lavender` | Drama tags, focus states |
| Peach | `--peach` | Action genre tag |
| Sky | `--sky` | Sci-Fi genre tag |
| Coral | `--coral` | Thriller accent |

**CSS Variables:**
```css
:root {
  --pink: #ffb3c6;
  --mint: #b5ead7;
  --lavender: #d4b8f0;
  --peach: #ffd6a5;
  --sky: #a8d8ea;
  --shadow: 4px 4px 0px var(--ink);
}
```

---

## 📊 Sample Movie Data

The app comes pre-loaded with 8 classic and modern films:

```javascript
const movies = [
  { id: 1, title: "Inception", year: 2010, genre: "scifi", rating: 5, watched: true },
  { id: 2, title: "The Dark Knight", year: 2008, genre: "action", rating: 5, watched: false },
  { id: 3, title: "Parasite", year: 2019, genre: "thriller", rating: 5, watched: true },
  { id: 4, title: "The Grand Budapest Hotel", year: 2014, genre: "comedy", rating: 4, watched: true },
  { id: 5, title: "Interstellar", year: 2014, genre: "scifi", rating: 5, watched: false },
  { id: 6, title: "Spirited Away", year: 2001, genre: "animation", rating: 5, watched: true },
  { id: 7, title: "Whiplash", year: 2014, genre: "drama", rating: 4, watched: false },
  { id: 8, title: "Everything Everywhere All at Once", year: 2022, genre: "scifi", rating: 5, watched: false },
];
```

---

## 🔧 Browser Support

| Browser | Support |
|---------|---------|
| Chrome | ✅ Full |
| Firefox | ✅ Full |
| Safari | ✅ Full |
| Edge | ✅ Full |
| IE 11 | ❌ Not supported (ES6+ required) |

---

## 📚 Learning Resources Used

- **Vanilla JavaScript** - No frameworks, pure DOM manipulation
- **CSS Grid** - Responsive layout system
- **CSS Variables** - Dynamic theming
- **Array Methods** - `map()`, `filter()`, `reduce()`, `push()`, `splice()`
- **Template Literals** - Dynamic HTML string generation
- **Arrow Functions** - ES6+ callback syntax
- **Destructuring** - Object and array decomposition (Part 2)
- **Spread Operator** - Array/object cloning (Part 2)

---

## 🎓 Educational Purpose

This project is part of the **JavaScript Core II** course series, designed to teach:
- ✅ DOM manipulation fundamentals
- ✅ Array and object handling
- ✅ Modern ES6+ syntax
- ✅ Responsive web design
- ✅ CSS custom properties
- ✅ Event-driven programming (upcoming)
- ✅ Immutable data patterns (upcoming)
- ✅ Functional array methods (upcoming)

---

## 🚧 Roadmap

### Phase 1: Foundations ✅
- [x] Render movie cards
- [x] Display movie data
- [x] Star rating system
- [x] Watch status badges
- [x] Genre color coding
- [x] Responsive grid layout

### Phase 2: Interactivity 🔄
- [ ] Add new movies via form
- [ ] Delete movies from list
- [ ] Toggle watch status
- [ ] Immutable state management
- [ ] Prevent direct array mutations

### Phase 3: Advanced Features 🎬
- [ ] Filter by genre with active state
- [ ] Live statistics (total, watched, unwatched)
- [ ] Search movies by title
- [ ] Sort by rating, year, or title
- [ ] Local storage persistence
- [ ] Dark mode toggle

### Phase 4: Polish & Deployment ✨
- [ ] Unit tests with Jest
- [ ] Accessibility audit (WCAG)
- [ ] Performance optimization
- [ ] GitHub Pages deployment
- [ ] Mobile app version (React Native)

---

## 💻 Technologies & Techniques

```
Frontend Stack
├── HTML5 (Semantic structure)
├── CSS3 (Grid, Flexbox, Variables, Animations)
└── JavaScript ES6+ (Modules, Arrow Functions, Template Literals)

Concepts Covered
├── DOM Manipulation
├── Event Handling
├── Array Methods
├── Object Destructuring
├── Immutability Patterns
└── Responsive Design
```

---

## 📝 Code Style Guide

This project follows these conventions:

```javascript
// Use camelCase for variables and functions
const myVariable = "value";
function buildCard(movie) { }

// Use const by default, let if needed
const x = 1;  // ✅ Most cases
let counter = 0;  // ✅ If reassignment needed

// Use arrow functions for callbacks
movies.map(movie => movie.genre);

// Use template literals for strings
const message = `Hello, ${name}!`;

// Use for...of for array iteration (when index not needed)
for (const movie of movies) { }

// Use descriptive variable names
const movieGenre = "scifi";  // ✅ Clear
const mg = "scifi";  // ❌ Unclear
```

---

## 🤝 Contributing

This is a learning project. Feel free to:
- Fork and experiment
- Submit issues if you find bugs
- Create pull requests with improvements
- Share with other learners

**Note:** Part 2 & 3 implementations coming soon. Watch this repo for updates!

---

## 📞 Contact & Support

**Developer:** Mian Hassan  
**GitHub:** [@mianhasssan](https://github.com/mianhasssan)  
**LinkedIn:** [Connect](https://linkedin.com/in/mianhasssan)  

Questions or suggestions? Open an issue or reach out!

---

## 📄 License

MIT License - Feel free to use this project for learning purposes.

```
MIT License

Copyright (c) 2024 Mian Hassan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
```

---

## 🎬 Project Showcase

**Live Demo:** [View on GitHub Pages](#) *(coming soon)*

**Features in Action:**
- 🎨 Colorful, responsive card layout
- ⭐ Interactive star rating system
- 🏷️ Genre-based color coding
- 📱 Mobile-friendly grid
- ✨ Smooth animations and transitions
- 🔄 Real-time list updates *(Part 2+)*

---

## 🔗 Related Projects

- **Vibe Check Machine** - Personality quiz with vanilla JS
- **Grammar Checker AI** - NLP-powered writing tool
- **Smart Waste Sorter** - ML classification system
- **Constitutional AI Chatbot** - Pakistan legal document Q&A

---

## ⭐ Show Your Support

If this project helped you learn JavaScript, please give it a star! ⭐

```bash
# Clone it
git clone https://github.com/mianhasssan/my-movie-list.git

# Star it on GitHub
# Fork it for your own experiments
# Share it with fellow developers
```

---

<div align="center">

### Made with ❤️ by Mian Hassan
### Learning JavaScript, Building Cool Stuff 🚀

**[⬆ back to top](#-my-movie-list)**

</div>
