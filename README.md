# COSMOS | 宇宙演化史可视化 (Universe Evolution Visualization)

This project visualizes the history of the universe's evolution, from the Big Bang to the modern era, using Three.js and WebGL shaders.

## Project Structure

The project has been refactored from a single HTML file into a modular structure:

- **index.html**: The main entry point of the application.
- **css/**: Contains styling files.
  - `style.css`: Custom CSS for the application (timeline, UI overlays).
- **js/**: Contains JavaScript logic.
  - `main.js`: The core application logic, Three.js scene setup, animation loop, and UI updates.
  - `shaders.js`: GLSL shader codes (Vertex and Fragment shaders) for visual effects (stars, particles, fog, etc.).
  - `data.js`: Configuration data for the different eras of the universe (labels, descriptions, timestamps).
- **assets/**: (Optional) Directory for images or static assets.

## Technologies Used

- **HTML5**: Structure.
- **Tailwind CSS**: Utility-first CSS framework for rapid UI development.
- **Three.js**: 3D library for creating the visualization.
- **Lucide Icons**: Icon set for the UI.

## How to Run

Simply open `index.html` in a modern web browser. No build step is required.
