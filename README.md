# 🎬 MovieZone

## 📌 Project Overview

MovieZone is a React-based web application that enables users to browse and search trending movies. It fetches real-time movie data from The Movie Database (TMDB) API and presents it in a clean, card-based layout. Users can search for movies by keywords and view detailed information including ratings, release years, and plot summaries.

## ✨ Features

- 🧭 Browse trending and popular movies with a responsive UI
- 🔍 Search for movies using keywords
- 🎞️ Detailed movie cards displaying:
  - Movie poster
  - Title and release year
  - Rating (stars)
  - Genre information
  - Plot summary
  - Director and actors information
  - Link to movie details
- 📱 Mobile-friendly responsive design
- ⏳ Loading indicators and progress bar for improved user experience

## 📁 Folder Structure

```
├── public/                  # Static files and HTML template
│   ├── index.html           # Main HTML template
│   └── ...                  # Other static assets
├── src/                     # Source code
│   ├── components/          # React components
│   │   ├── MovieCard.js     # Individual movie display component
│   │   ├── Movies.js        # Main movie listing component
│   │   ├── Navbar.js        # Navigation and search component
│   │   └── Spinner.js       # Loading indicator component
│   ├── App.js               # Main application component
│   └── index.js             # Application entry point
├── .env                     # Environment variables
├── package.json             # Project dependencies and scripts
└── README.md                # Project documentation
```

## 🚀 Installation & Setup

```bash
# Clone the repository
git clone https://github.com/yourusername/moviezone.git

# Navigate to the project directory
cd moviezone

# Install dependencies
npm install

# Create a .env file in the root directory with your TMDB API key
# Example .env file:
REACT_APP_TMDB_API_KEY=${YOUR_TMDB_API_KEY}

# Start the development server
npm start
```

Open http://localhost:3000 in your browser to view the app.

## 🔧 Usage

### 🎥 Browsing Movies

Upon launch, the homepage displays a list of popular movies in card format. Each card includes:

- 🎬 Movie poster
- 🏷️ Title and release year
- ⭐ Rating
- 📝 Brief plot summary
- 🔗 Link to view more details

### 🔎 Searching for Movies

1. Use the search bar in the navigation bar
2. Enter keywords or a movie title
3. Press Enter or click the Search button
4. Movies matching your query will be displayed
5. To return to popular movies, click the MovieZone logo or Home link

## 📋 Requirements

### ⚙️ Dependencies

- Node.js (v14+ recommended)
- npm (v6+)
- React (v19.1.0)
- React Router DOM (v7.5.0)
- React Infinite Scroll Component (v6.1.0)
- React Top Loading Bar (v3.0.2)
- Bootstrap 5 (via CDN)

### 🌐 Browser Support

Tested on modern browsers:

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

### 🔑 API Requirements

- TMDB API key (sign up at https://www.themoviedb.org/ to obtain a key)

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create your feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Commit your changes:
   ```bash
   git commit -m "Add some feature"
   ```
4. Push to GitHub:
   ```bash
   git push origin feature/your-feature-name
   ```
5. Submit a Pull Request

## 📜 License

This project is licensed under the MIT License.

## 🔐 Environment Variables

This project uses the following environment variables that should be stored in a .env file:

```
REACT_APP_TMDB_API_KEY=${YOUR_TMDB_API_KEY}
```

**Security Note:** Never commit your actual API keys to GitHub. The .env file is included in .gitignore to prevent accidental exposure of sensitive information.

## 🙏 Acknowledgements

- 🎥 The Movie Database (TMDB) for providing movie data API
- 🧱 Bootstrap for responsive UI components
- ⚙️ Create React App for project scaffolding
- 🚀 React Router for application routing
- 📊 React Top Loading Bar for progress indication
