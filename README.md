Realtime Tracker

A real-time location tracking web application built using Node.js, Express.js, Socket.IO, and Leaflet.js. The application uses browser geolocation to track users' locations and displays location updates dynamically on an interactive map.

Features

Real-Time Location Tracking: Tracks geographical coordinates using the Browser Geolocation API.

WebSocket Communication: Uses Socket.IO for real-time, bidirectional communication between clients and server.

Live Location Updates: Shares location updates with connected clients.

Interactive Map: Uses Leaflet.js to display geographical locations on an interactive map.

Dynamic Location Markers: Updates map markers as new location coordinates are received.

Connection Handling: Handles client connections and disconnections.

Tech Stack

Backend: Node.js, Express.js

Real-Time Communication: Socket.IO, WebSockets

Frontend: HTML, CSS, JavaScript, EJS

Mapping: Leaflet.js

Browser API: Geolocation API

How It Works

A user opens the application and grants location permission.

The browser retrieves geographical coordinates using the Geolocation API.

Socket.IO sends location updates to the server.

The server broadcasts the received coordinates to connected clients.

Leaflet.js dynamically displays the locations on the map.

Installation and Setup

Clone the repository:

git clone https://github.com/divyanshipandit-code/Realtime-Tracker.git

Navigate to the project directory:

cd Realtime-Tracker

Install dependencies:

npm install

Start the application using the start command defined in package.json.

Open the application in your browser at:

http://localhost:3000

Learning Outcomes

Understanding real-time, event-driven communication.

Working with Socket.IO and WebSocket concepts.

Integrating browser Geolocation API.

Handling real-time location updates.

Building interactive maps using Leaflet.js.

Project Links

GitHub Repository: https://github.com/divyanshipandit-code/Realtime-Tracker

Live Demo: Add your verified Render URL here.

Author

Divyanshi Sharma
