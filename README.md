# MovieDB Explorer

A React movie explorer page that searches The Movie Database (TMDB), shows popular titles and the most frequently searched movies. It features a responsive browsing experience, debounced search, and uses Appwrite as a backend to store search trends.

## Stack

- React 19 and Vite
- TMDB API for movie discovery and search
- Appwrite Backend for search counts and trending data
- Tailwind CSS for styling

## Overview

This application loads popular movies on arrival and allows users to search TMDB catalog as they type. Each movie card displays its poster, rating, original language, and release year. Successful searches and their corresponding poster URLs are recorded in Appwrite, with repeated searches incrementing the count for each search term. The home page uses these counts and associated URLs to feature the five most-searched movies.

### Home and Trending

![Desktop Home View](/moviedb-explorer/public/showcase_1.png)

### Movie Search

![Mobile search View](/moviedb-explorer/public/showcase_2.png)

## Technical breakdown

### Movie data and search

The React page requests TMDB's popular discovery results on initial load. When someone enters a search, the input value is debounced for 250 ms before the app sends a TMDB movie search request. Results are rendered as reusable movie cards, with a fallback image when a poster is unavailable. Loading and request error states are reflected in the results area.

### How trending searches are kept

After a search returns at least one result, the app checks Appwrite for a document matching the exact search term. It increments that document's count when found. Otherwise, it creates a document with a count of one and saves the first matching movie's TMDB ID and poster URL. The home page requests up to five documents ordered by count and displays their posters as Trending Movies. This makes the trending row reflect repeated searches made through this app rather than TMDB's own trending feed.

### Responsive UI and delivery shape

This layout uses responsive Tailwind CSS utilities to adapt the movie grid and search sections to smaller screens. While Vite produces a static frontend bundle that can be served by a static hosting provider.
