# 3D Music Player

A web-based 3D interactive music player featuring a virtual environment with audio playback capabilities.

## Features

- **3D Environment**: Immersive 3D world with various interactive objects including a boom box, speakers, clock, and more
- **Audio Playback**: Play songs from the integrated music library
- **Physics Interactions**: Realistic physics for object interactions
- **Time System**: Dynamic time progression affecting the scene
- **Event Handling**: Responsive controls and user interactions

## Technologies Used

- **Three.js**: 3D graphics and rendering
- **JavaScript (ES6+)**: Core application logic
- **HTML5**: Structure and canvas rendering
- **CSS3**: Styling and animations
- **Web Audio API**: Audio processing and playback

## Project Structure

```
├── index.html          # Main HTML file
├── index.js           # Application entry point
├── index.css          # Styles and animations
├── js/                # JavaScript modules
│   ├── Application.js # Main application class
│   ├── AudioHandler.js# Audio management
│   ├── PhysicsHandler.js # Physics simulation
│   ├── World.js       # 3D world management
│   ├── Player.js      # Player controls
│   ├── Time.js        # Time system
│   └── objects/       # 3D object classes
├── assets/            # 3D models, textures, and audio
│   ├── models/        # 3D model files
│   ├── songs/         # Audio files
│   └── textures/      # Texture images
└── README.md          # This file
```

## Setup and Installation

1. **Clone or download** the project files
2. **Open `index.html`** in a modern web browser that supports WebGL
3. **Ensure** your browser has JavaScript enabled and WebGL support

### Requirements

- Modern web browser with WebGL support (Chrome, Firefox, Safari, Edge)
- No additional dependencies or installations required

## Usage

- **Navigation**: Use mouse to look around the 3D environment
- **Interaction**: Click on objects to interact with them
- **Audio**: The boom box and speakers will play music automatically
- **Controls**: Follow on-screen hints for specific interactions

## Browser Compatibility

- Chrome 51+
- Firefox 45+
- Safari 10+
- Edge 79+

## Contributing

Feel free to fork this project and submit pull requests for improvements or bug fixes.

## License

This project is open source. Please check individual asset licenses for usage restrictions.