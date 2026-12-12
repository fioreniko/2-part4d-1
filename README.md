## React + Vite + JSON Server

### FullStackOpen – Part 2d – Altering data in server:
- ### Sending Data to the Server
- ### Changing the Importance of Notes


Exercise description:
https://fullstackopen.com/en/part2/altering_data_in_server

### How the application works
This project uses React, Axios and JSON Server.
- GET: Fetches notes from the backend when the application starts.
- POST: Saves a new note to the backend.
- PUT: Updates a note's importance when the toggle button is clicked.
- Filter: Displays all notes or only important notes.

### Note: Local Backend and GitHub Pages
This project uses Axios to communicate with a local JSON Server backend:
```js
axios.get('http://localhost:3001/notes')
```

#### Running the project locally
Two servers are required:
1. Start the backend (JSON Server) on port 3001.
2. Start Vite with npm run dev.
The frontend uses Axios to fetch, add and update notes through the backend at http://localhost:3001/notes. 

#### GitHub Pages:
Not published. GitHub Pages hosts only the frontend, while this project requires a backend for its main functionality. Publishing it without hosting the backend separately would result in a non-functional application.