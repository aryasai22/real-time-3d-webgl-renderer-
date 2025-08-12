# Real-Time 3D Shader-Based Renderer in WebGL

A small WebGL demo that demonstrates real-time 3D rendering with advanced lighting and shading techniques. This project showcases the implementation of:

- **Phong Illumination Model** - A comprehensive lighting model that simulates realistic light reflection
- **Gouraud Shading** - Vertex-based shading technique for smooth color interpolation
- **Phong Shading** - Fragment-based shading for more realistic lighting calculations

## Features

- Real-time 3D rendering using WebGL
- Interactive 3D objects (cube, sphere, teapot, plane, hose, knot)
- Dynamic lighting controls
- Material property adjustments
- Color picker for object customization
- Smooth camera controls and object rotation

## Prerequisites

- A modern web browser with WebGL support
- Python 3.x (for local development server)
- Basic understanding of 3D graphics concepts

## Installation & Setup

1. Clone or download this repository
2. Navigate to the project directory
3. Run the local development server:

```bash
./phong.sh
```

Alternatively, you can start a Python HTTP server manually:

```bash
python -m http.server 8000
# or
python3 -m http.server 8000
```

4. Open your browser and navigate to `http://localhost:8000`

## Usage

### Controls
- **Mouse**: Rotate the 3D scene and objects
- **Color Picker**: Change object colors and material properties
- **UI Controls**: Adjust lighting parameters and material settings

### 3D Objects
The demo includes several 3D objects to experiment with:
- Cube
- Sphere  
- Teapot (Utah teapot)
- Plane
- Hose
- Knot

### Lighting Parameters
- Ambient light intensity
- Diffuse reflection
- Specular reflection
- Shininess factor

## Technical Details

This project demonstrates:
- WebGL shader programming (vertex and fragment shaders)
- 3D mathematics and transformations
- Real-time lighting calculations
- Interactive 3D graphics in the browser

## Project Structure

```
phong-demo-project/
├── index.html          # Main HTML file
├── js/
│   ├── renderer.js     # WebGL rendering engine
│   ├── shapes.js       # 3D object definitions
│   ├── MV.js          # Matrix/Vector math library
│   └── webgl-utils.js # WebGL utility functions
├── css/                # Styling and UI components
└── *.txt               # 3D object data files
```

## Browser Compatibility

- Chrome/Chromium (recommended)
- Firefox
- Safari
- Edge

## Credits

This is a modified version of the original code from:
http://multivis.net/lecture/phong.html

The project serves as an educational tool for learning WebGL, 3D graphics programming, and advanced lighting techniques.

## Screenshot

![Screenshot](phong-screenshot.jpg)

## License

This project is provided for educational purposes. Please refer to the original source for licensing information.
