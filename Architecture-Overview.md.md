# Architecture Overview

The **Jigsaw Puzzle** is built using a purely frontend architecture, relying on native web APIs without any external frameworks or libraries. This ensures a lightweight footprint and demonstrates mastery of core web technologies.

> [!TIP]
> This project is an excellent example of how to build interactive, state-driven applications using only vanilla JavaScript.

## System Components
1. **Presentation Layer**: Built with semantic HTML5 and styled with vanilla CSS3 for a responsive and engaging user interface.
2. **Game Logic Engine**: A custom JavaScript engine that handles game state (`puzzleState`), shuffles pieces, and checks for win conditions.
3. **Media Handling**: 
   - Utilizes the `FileReader` API for local image uploads.
   - Leverages the `MediaDevices.getUserMedia()` API to capture webcam feeds.
   - Uses the `Canvas API` to dynamically slice the selected image into puzzle pieces.
4. **Interaction Layer**: Implements the native HTML5 Drag and Drop API for intuitive movement of puzzle pieces between the tray and the board.
5. **Audio Engine**: A custom wrapper around the `AudioContext` API providing sound effects for user actions.
