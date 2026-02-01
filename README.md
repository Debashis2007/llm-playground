---
title: LLM Playground
emoji: 🧠
colorFrom: indigo
colorTo: purple
sdk: static
pinned: false
license: mit
---

# LLM Playground 🧠

An interactive educational web application for learning about Large Language Models (LLMs). This playground provides visual explanations, interactive demos, and hands-on experiments to understand the key concepts behind modern AI language models.

![LLM Playground](https://img.shields.io/badge/LLM-Playground-6366f1?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## 📚 Contents

The playground covers the complete LLM lifecycle:

### 1. LLM Overview and Foundations
- What are Large Language Models?
- Evolution timeline (GPT-1 to GPT-4, LLaMA, etc.)
- LLM training pipeline overview

### 2. Pre-Training
- **Data Collection**: Manual crawling, Common Crawl
- **Data Cleaning**: RefinedWeb, Dolma, FineWeb pipelines
- **Tokenization**: BPE (Byte Pair Encoding) with interactive demo
- **Architecture**: Transformers, attention mechanism, GPT family, LLaMA family
- **Text Generation**: Greedy search, beam search, top-k, top-p sampling

### 3. Post-Training
- **Supervised Fine-Tuning (SFT)**: Instruction-following training
- **RLHF**: Reinforcement Learning from Human Feedback
  - Reward models
  - PPO (Proximal Policy Optimization)
  - DPO (Direct Preference Optimization)
- **Verifiable Tasks**: Math, code execution, fact verification

### 4. Evaluation
- **Traditional Metrics**: Perplexity, BLEU, ROUGE, F1
- **Benchmarks**: MMLU, HellaSwag, HumanEval, GSM8K, TruthfulQA, MT-Bench
- **Human Evaluation**: Chatbot Arena, Elo ratings, leaderboards

### 5. Chatbots' Overall Design
- Architecture layers (UI, Orchestration, Processing, Data)
- Conversation memory strategies
- RAG (Retrieval Augmented Generation)
- Function/Tool calling
- Safety and guardrails
- System prompt engineering

## 🎮 Interactive Demos

The playground includes several hands-on interactive demonstrations:

| Demo | Description |
|------|-------------|
| **Data Cleaning Pipeline** | Clean messy text with various filters |
| **Tokenization Visualizer** | See how text is tokenized (word, character, BPE) |
| **Attention Visualization** | Visualize self-attention patterns |
| **Text Generation Simulator** | Compare sampling methods with adjustable parameters |
| **Reward Model Simulator** | Experience RLHF preference comparison |
| **Benchmark Comparison Chart** | Compare model performance across benchmarks |
| **Mini Chatbot** | Interactive chat to test LLM concepts |

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No build tools or dependencies required!

### Running Locally

1. Clone or download this repository:
```bash
git clone https://github.com/yourusername/LLMPlayGround.git
cd LLMPlayGround
```

2. Open `index.html` in your browser:
```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

Or use a local server for best results:
```bash
# Python 3
python -m http.server 8000

# Node.js (if npx is available)
npx serve .
```

Then visit `http://localhost:8000` in your browser.

### Using VS Code Live Server

1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

## 📁 Project Structure

```
LLMPlayGround/
├── index.html          # Main HTML page with all sections
├── css/
│   └── styles.css      # Complete styling with dark/light themes
├── js/
│   └── main.js         # Interactive demos and functionality
├── assets/             # (Optional) Images and media
├── .github/
│   └── copilot-instructions.md
└── README.md           # This file
```

## 🎨 Features

- **🌙 Dark/Light Theme**: Toggle between themes for comfortable reading
- **📱 Responsive Design**: Works on desktop, tablet, and mobile
- **🎯 Smooth Navigation**: Section-based navigation with scroll spy
- **⚡ No Dependencies**: Pure HTML, CSS, and JavaScript
- **🔧 Modular Code**: Clean, well-organized JavaScript classes

## 🛠️ Customization

### Adding New Content

1. Add new sections in `index.html` following the existing pattern:
```html
<section id="new-section" class="section">
    <div class="section-header">
        <h2><i class="fas fa-icon"></i> Section Title</h2>
        <p>Section description</p>
    </div>
    <!-- Content here -->
</section>
```

2. Add navigation link:
```html
<li><a href="#new-section" class="nav-link">New Section</a></li>
```

### Modifying Themes

Edit CSS variables in `css/styles.css`:
```css
:root {
    --accent-primary: #6366f1;  /* Change primary color */
    --bg-primary: #ffffff;       /* Change background */
    /* ... */
}
```

### Adding Interactive Demos

Create a new class in `js/main.js`:
```javascript
class NewDemo {
    constructor() {
        // Initialize elements
        this.init();
    }

    init() {
        // Add event listeners
    }
}

// Initialize in DOMContentLoaded
new NewDemo();
```

## 📖 Learning Resources

The playground references these key papers:

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) - Transformer architecture
- [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) - GPT-3
- [LLaMA: Open and Efficient Foundation Language Models](https://arxiv.org/abs/2302.13971)
- [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) - InstructGPT/RLHF

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Add new interactive demos
- Improve explanations
- Fix bugs
- Add new sections

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Font Awesome for icons
- Google Fonts (Inter, JetBrains Mono)
- The AI/ML research community for the amazing papers and models

---

**Happy Learning! 🚀**

*Built with ❤️ for the AI education community*
