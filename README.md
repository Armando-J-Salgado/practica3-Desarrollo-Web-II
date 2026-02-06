# Movie Search Application

## Description
A React-based web application that allows users to search for movies using the OMDb API. Users can view movie details, rate movies, and maintain a list of watched movies with their personal ratings.

## Project Structure
```
node_modules/
public/
src/
├── components/
│   ├── Box.jsx
│   ├── Movie.jsx
│   ├── MovieDetail.jsx
│   ├── Nav.jsx
│   ├── StarRating.jsx
│   └── WatchedMovie.jsx
├── hooks/
│   ├── useFetchMovieDetails.js
│   └── useFetchMovies.js
├── App.jsx
├── index.css
└── main.jsx
index.html
package-lock.json
package.json
README.md
```
## Installation & Usage

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn package manager

### Setup Instructions

1. **Install dependencies:**
    ```bash
    npm install
    ```

2. **Start the development server:**
    ```bash
    npm run dev
    ```

3. **Build for production:**
    ```bash
    npm run build
    ```

4. **Preview production build:**
    ```bash
    npm run preview
    ```

### Getting an OMDb API Key
1. Visit [OMDb API](http://www.omdbapi.com/)
2. Request a free API key
3. Add your key to the environment configuration

### How to Use
- Enter a movie title in the search bar
- Click search to view results
- Select a movie to see detailed information
- Use the star rating system to rate movies
- Add movies to your watched list
- View all rated movies in the watched section

## Link to see in production
[View Live Demo](https://lighthearted-rugelach-398a1e.netlify.app/)