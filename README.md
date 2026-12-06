# BrightPath Academy — Frontend

## Project Overview

BrightPath Academy is an after-school lesson booking website developed for my CST3144 Full Stack Development coursework.

The website allows customers to browse available lessons, search and sort them, add lessons to a shopping cart, and complete a booking.

The application uses Vue.js for the frontend and connects to a Node.js and Express.js backend. Lesson and booking information is stored in MongoDB Atlas.

## Technologies Used

- Vue 3
- Vite
- JavaScript
- HTML and CSS
- Fetch API
- GitHub Pages

## Main Features

- Displays 10 after-school lessons with their locations, prices, and available spaces.
- Shows an image for each lesson.
- Allows customers to search lessons.
- Sorts lessons by subject, location, price, and available spaces in ascending or descending order.
- Allows customers to add and remove lessons from their shopping cart.
- Calculates the total price in AED.
- Disables booking when a lesson is fully booked.
- Validates customer information during checkout.
- Sends booking information to the backend using the Fetch API.
- Displays a booking confirmation after a successful order.
- Refreshes lesson availability using information from the backend.
- Uses a responsive layout for desktop and mobile screens.

## Project Links

**Live Website:**  
https://yazan19998.github.io/Brightpath-frontend/

**Frontend GitHub Repository:**  
https://github.com/yazan19998/Brightpath-frontend

**Backend GitHub Repository:**  
https://github.com/yazan19998/Brightpath-backend

**Backend API:**  
https://brightpath-api-m00944544.onrender.com

## Running the Frontend Locally

Make sure Node.js and npm are installed.

1. Download or clone the frontend repository.
2. Open the project folder in VS Code.
3. Open the terminal and install the dependencies:

```bash
npm install
```

4. Start the development server:

```bash
npm run dev
```

5. Open the local URL displayed in the terminal.

The development version connects to the backend using the API address configured in `src/App.vue`. If that address is `http://localhost:3000`, the Express backend must also be running locally.

## Production Build

To create a production build, run:

```bash
npm run build
```

This creates the `dist` folder containing the files needed for deployment.

The frontend is deployed to GitHub Pages using GitHub Actions.

## Backend and Database

The frontend communicates with the Express backend using `fetch()`.

The main API endpoints are:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/lessons` | Retrieve available lessons |
| POST | `/orders` | Save a customer booking and update availability |
| PUT | `/lessons/:id` | Update lesson information |

The backend is hosted on Render and connects to MongoDB Atlas.

The database contains two collections:

- `lesson` — stores lesson topics, locations, prices, and available spaces.
- `order` — stores customer booking information and selected lessons.

## Testing

The application was tested using the browser, Postman, and MongoDB Compass.

Testing included lesson retrieval, searching, sorting, cart operations, checkout validation, saving orders, and updating available spaces.

The GET, POST, and PUT endpoints were also tested through Postman.

## Coursework

CST3144 — Full Stack Development

BrightPath Academy is a coursework demonstration project and uses sample lesson information and test bookings.