# 🎬 My Movie List

> A vibrant, interactive movie tracking application built with **vanilla JavaScript, HTML, and CSS**. Add movies, rate them, manage your collection with style.

![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-yellow?style=flat-square) ![HTML5](https://img.shields.io/badge/HTML5-Semantic-orange?style=flat-square) ![CSS3](https://img.shields.io/badge/CSS3-Modern-blue?style=flat-square) ![Status](https://img.shields.io/badge/Part%202-Complete%20✅-brightgreen?style=flat-square)

---

## ✨ Features (Part 2 Complete)

### 📽️ Core Functionality
- **Add Movies** - Quickly add new movies with title, year, genre, and rating
- **Delete Movies** - Remove movies from your collection
- **Rate & Review** - Give movies a 1-5 star rating system
- **Watch Status** - Mark movies as "Watched" or "Unwatched"
- **Genre Tags** - Organize by Action, Drama, Comedy, Sci-Fi, Thriller, Animation

### 🎨 User Experience
- **Responsive Grid Layout** - Auto-adapts from mobile to desktop
- **Smooth Animations** - Cards fade in with spring animations
- **Color-Coded Genres** - Each genre has its own vibrant color
- **Form Validation** - Title required, auto-date fallback
- **Immutable State** - All updates preserve original data

---

## 🚀 Quick Start

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No dependencies required!

### Installation

```bash
# Clone the repository
git clone https://github.com/mianhasssan/my-movie-list.git

# Navigate to project
cd my-movie-list

# Open in browser
open index.html
```

---

## 📁 Project Structure

```
my-movie-list/
├── index.html          # HTML structure
├── index.css           # Styling with CSS variables
├── index.js            # JavaScript (Part 1 & 2)
└── README.md           # This file
```

---

## 🎓 Learning Path

### **Part 1: Arrays & Objects** ✅
- Render movie cards with `for...of` loop
- Display object properties
- Star rating system
- Genre color coding

**Key Concepts:**
```javascript
// Arrow functions
const starsFromRating = (rating) => "★".repeat(rating) + "☆".repeat(5 - rating);

// For...of loop
for (const movie of movies) {
  const card = buildCard(movie);
  grid.appendChild(card);
}

// Array.map() for transformations
const cards = movieList.map((movie) => buildCard(movie));
```

---

### **Part 2: Destructuring, Spread & Immutability** ✅ COMPLETE
- ✅ Destructure movie objects in function parameters
- ✅ Use spread operator (`...`) for array cloning
- ✅ Add movies without mutating original array
- ✅ Delete movies with immutable `filter()`
- ✅ Form validation and handling
- ✅ Real-time list updates

**Key Concepts:**
```javascript
// Destructuring in parameters
function buildCard({ id, title, year, genre, rating, watched }) {
  // Properties available directly
}

// Spread operator - Clone array (immutable)
currentMovies = [...currentMovies, newMovie];

// Filter - Create new array without item (immutable)
currentMovies = currentMovies.filter(movie => movie.id !== id);

// Map - Transform with new values (immutable)
currentMovies = currentMovies.map(movie =>
  movie.id === id ? { ...movie, watched: !movie.watched } : movie
);
```

---

### **Part 3: Array Methods (map/filter/reduce)** 📅 Coming Next
- Genre filter buttons
- Watch status filtering
- Live statistics with `reduce()`
- Toggle watch status
- Search and sort (bonus)

---

## 💡 Code Examples

### Adding a Movie
```javascript
function handleAdd() {
  const title = document.getElementById("input-title").value.trim();
  
  if (!title) {
    alert("Please enter a movie title!");
    return;
  }
  
  addMovie(title, year, genre, rating);
  document.getElementById("input-title").value = ""; // Clear form
}

function addMovie(title, year, genre, rating) {
  const newMovie = {
    id: Date.now(),
    title,
    year: Number(year),
    genre,
    rating: Number(rating),
    watched: false,
  };

  // Immutable: spread creates new array
  currentMovies = [...currentMovies, newMovie];
  applyFilterAndRender();
}
```

### Deleting a Movie
```javascript
function deleteMovie(id) {
  // Immutable: filter creates new array without deleted movie
  currentMovies = currentMovies.filter((movie) => movie.id !== id);
  applyFilterAndRender();
}
```

### Rendering the Grid
```javascript
function renderMovies(movieList) {
  const app = document.getElementById("app");
  app.innerHTML = "";

  const grid = document.createElement("div");
  grid.className = "movie-grid";

  // Map creates cards, forEach adds to DOM
  const cards = movieList.map((movie) => buildCard(movie));
  cards.forEach((card) => grid.appendChild(card));

  app.appendChild(grid);
}
```

---

## 🎨 Color Palette

| Color | CSS Variable | Usage |
|-------|-------------|-------|
| Pink | `--pink` | Primary accents |
| Mint | `--mint` | Buttons, animations |
| Lavender | `--lavender` | Focus, active states |
| Peach | `--peach` | Action genre |
| Sky | `--sky` | Sci-Fi genre |
| Coral | `--coral` | Thriller accent |

---

## 📊 Sample Data

Pre-loaded with 8 movies:
```javascript
const movies = [
  { id: 1, title: "Inception", year: 2010, genre: "scifi", rating: 5, watched: true },
  { id: 2, title: "The Dark Knight", year: 2008, genre: "action", rating: 5, watched: false },
  // ... 6 more movies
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
| IE 11 | ❌ ES6+ required |

---

## 📚 Technologies

- **HTML5** - Semantic structure
- **CSS3** - Grid, Flexbox, Variables, Animations
- **JavaScript ES6+** - Arrow functions, Destructuring, Spread operator

---

## 🚧 Roadmap

### ✅ Part 1: Render & Display
- [x] Movie cards
- [x] Star ratings
- [x] Genre colors
- [x] Responsive layout

### ✅ Part 2: Add & Delete (COMPLETE)
- [x] Add movies with form
- [x] Delete movies
- [x] Form validation
- [x] Immutable updates
- [x] Spread operator

### 📅 Part 3: Filter & Stats (Next)
- [ ] Genre filter buttons
- [ ] Watch status filtering
- [ ] Live statistics
- [ ] Toggle watched
- [ ] Search functionality

### 🎬 Future Enhancements
- [ ] Local storage persistence
- [ ] Dark mode toggle
- [ ] Sort options
- [ ] Movie search
- [ ] GitHub Pages deployment

---

## 🤝 Contributing

This is a learning project. Feel free to:
- Fork and experiment
- Submit improvements
- Share with learners

---

## 📞 Contact

**Developer:** Mian Hassan  
**GitHub:** [@mianhasssan](https://github.com/mianhasssan)

---

## 📄 License

MIT License - Free to use for learning purposes.

---

<div align="center">

### Part 1 ✅ | Part 2 ✅ | Part 3 📅

**Made with ❤️ by Mian Hassan**  
**Learning JavaScript, Building Cool Stuff 🚀**

**[⬆ back to top](#-my-movie-list)**

</div>
