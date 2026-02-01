# LLM Playground - Development Instructions

## Project Overview
This is an interactive educational web application for learning about Large Language Models (LLMs).

## Tech Stack
- HTML5
- CSS3 (with CSS Variables for theming)
- Vanilla JavaScript (ES6+)
- Font Awesome Icons
- Google Fonts (Inter, JetBrains Mono)

## Project Structure
```
LLMPlayGround/
├── index.html          # Main HTML page with all sections
├── css/
│   └── styles.css      # Complete styling with dark/light themes
├── js/
│   └── main.js         # Interactive demos and functionality
├── assets/             # (Optional) Images and media
└── README.md           # Project documentation
```

## Development Guidelines

### CSS
- Use CSS custom properties (variables) for colors, spacing, and typography
- Follow BEM-like naming conventions for CSS classes
- Mobile-first responsive design approach

### JavaScript
- Use ES6+ class-based organization
- Each interactive demo should be its own class
- Initialize all components in DOMContentLoaded event
- Keep demos modular and independent

### Adding New Sections
1. Add HTML structure in `index.html`
2. Add navigation link in the navbar
3. Style in `css/styles.css`
4. Add interactivity in `js/main.js` if needed

### Theme Support
- Light theme is default
- Dark theme uses `[data-theme="dark"]` selector
- All colors should use CSS variables for theme compatibility

## Running the Project
1. Open `index.html` directly in a browser, or
2. Use a local server: `python -m http.server 8000`
3. Use VS Code Live Server extension

## Content Sections
1. LLM Overview and Foundations
2. Pre-Training (Data, Tokenization, Architecture, Generation)
3. Post-Training (SFT, RLHF)
4. Evaluation (Metrics, Benchmarks, Leaderboards)
5. Chatbots Design
6. Interactive Playground
