# Local Setup & Installation

Since this project is built entirely with vanilla web technologies, setting it up locally is incredibly simple.

## Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge).
- (Optional but recommended) A local web server like VS Code Live Server or Python's `http.server` to avoid CORS issues when loading local images or using the webcam.

## Installation Steps
1. **Clone the repository:**
   ```bash
   git clone https://github.com/danielharton/jigsaw-puzzle.git
   cd jigsaw-puzzle
   ```
2. **Serve the application:**
   To ensure the Webcam and File APIs work correctly, serve the files over HTTP rather than opening the HTML file directly via `file://`.
   
   *Using Python 3:*
   ```bash
   python -m http.server 8000
   ```
   
   *Using Node.js (http-server):*
   ```bash
   npx http-server
   ```
3. **Open in Browser:**
   Navigate to `http://localhost:8000` (or the port specified by your server) to start playing!
