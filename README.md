# AI NLP Analysis: Language Model Evaluation

Comprehensive Jupyter notebook evaluating GPT-based language models using LangChain and OpenRouter API. Includes feature testing, performance metrics, visualizations, and ethical analysis.

## 🚀 Quick Start

### Setup
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### Configure
Create `.env`:
```
OPENAI_API_KEY=your_api_key
```

### Run
```bash
jupyter notebook "AI NLP Analysis.ipynb"
```

## 📊 Key Features

- **4 Feature Tests**: Concept explanation, context retention, creativity, domain adaptability
- **Performance Metrics**: 6 dimensions scored (Context 8.5, Creativity 8.0, Grammar 9.5, Domain 8.2, Accuracy 7.5, Speed 8.8)
- **3 Visualizations**: Complexity analysis, domain heatmap, strengths vs limitations
- **Research Analysis**: 4 research questions with detailed answers
- **Ethical Framework**: 6 ethical issues with mitigation strategies

## 🤖 Research Questions

1. **Context Retention?** - 8.5/10, strong within moderate lengths
2. **Prompt Complexity Impact?** - Sweet spot at 20-50 words
3. **Creative Capabilities?** - Excellent at diverse, coherent generation
4. **Factual Accuracy Limits?** - Prone to hallucination, requires fact-checking

## ⚖️ Ethical Issues

- Bias in training data
- Hallucination of facts
- Privacy concerns
- Over-dependence on AI
- Environmental impact
- Misuse potential

## 🎯 Use Cases

Customer service, content generation, code assistance, educational tutoring, research synthesis

## 📁 Project Structure

```
├── AI NLP Analysis.ipynb
├── README.md
├── .gitignore
├── requirements.txt
└── *.png (generated visualizations)
```

## 📦 Dependencies

langchain, langchain-openai, numpy, pandas, matplotlib, seaborn, python-dotenv

## ✅ Status

Complete and ready for production
