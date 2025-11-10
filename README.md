# 🛍️ Fashion RAG Chatbot

> An intelligent AI-powered chatbot for Fashion Forward Hub that combines Retrieval-Augmented Generation (RAG) with vector search to deliver smart product recommendations and customer support.

## ✨ Overview

This project implements a sophisticated chatbot system that understands customer queries, retrieves relevant fashion products from a vector database, and provides personalized responses using LLM technology.

**Key Capabilities:**
- 🤖 Intelligent query routing (FAQ vs Product queries)
- 🔍 Semantic product search with metadata filtering
- 🎨 Creative outfit suggestions for specific occasions
- 📊 Technical product information and availability

---

## 🚀 Features

### Smart Query Classification
Automatically detects whether users are asking about:
- **FAQ**: Store policies, shipping, returns, contact info
- **Products**: Specific items, styling advice, recommendations

### Dynamic Response Generation
- **Technical Queries**: Precise product details with low randomness
- **Creative Queries**: Imaginative fashion suggestions with higher creativity

### Advanced Product Search
- Vector-based semantic search using Weaviate
- Intelligent metadata filtering (color, season, price, gender, etc.)
- Adaptive filter relaxation when results are limited

---

## 📁 Project Structure

```
RAG Based Chatbot/
├── dataset/
│   ├── clothes.csv              # Raw product data
│   ├── clothes_json.joblib      # 44,423 processed products
│   └── faq.joblib              # FAQ database
├── rag_chatbot.ipynb           # Main implementation
├── flask_app.py                # Web server
├── weaviate_server.py          # Vector database server
└── clothing_ft_format.csv      # Formatted data
```

---

## 🎯 How It Works

```mermaid
graph LR
    A[User Query] --> B{Query Type?}
    B -->|FAQ| C[FAQ Database]
    B -->|Product| D[Classify Nature]
    D --> E{Technical or Creative?}
    E -->|Technical| F[Low Temperature]
    E -->|Creative| G[High Temperature]
    F --> H[Extract Metadata]
    G --> H
    H --> I[Vector Search + Filters]
    I --> J[Generate Response]
    C --> K[Direct Answer]
    J --> L[Response with Product IDs]
    K --> L
```

---

## 📊 Data Overview

### Product Database (44,423 items)
| Field | Description | Examples |
|-------|-------------|----------|
| `gender` | Target audience | Men, Women, Unisex |
| `masterCategory` | Main category | Apparel, Footwear, Accessories |
| `articleType` | Product type | Shirts, Dresses, Shoes |
| `baseColour` | Primary color | Blue, Red, Black |
| `season` | Suitable season | Summer, Winter, All seasons |
| `usage` | Occasion | Casual, Formal, Sports |
| `price` | Cost in USD | $20 - $500 |

### FAQ Database
- 25+ common questions
- Categories: General info, Returns, Shipping, Support

---

## 💻 Tech Stack

- **LLM**: Meta Llama 3.2 3B Instruct Turbo
- **Vector DB**: Weaviate (Port: 8079, gRPC: 50050)
- **Backend**: Flask
- **Libraries**: weaviate-client, joblib, json

---

## 🎯 Example Queries

### FAQ Questions
```
"What is your return policy?"
"How can I contact customer support?"
"What are your store hours?"
```

### Product Search (Technical)
```
"Do you have blue dresses under $200?"
"Show me three T-shirts for summer"
"What's the price of men's formal shoes?"
```

### Style Recommendations (Creative)
```
"Create a look for a beach wedding"
"Suggest an outfit for a museum visit"
"What should I wear to a night party?"
```

---

## 🔧 Key Components

### 1. Query Router
Classifies queries into FAQ or Product categories with high accuracy using few-shot prompting.

### 2. Metadata Extractor
Converts natural language to structured JSON filters:
```json
{
  "gender": ["Women"],
  "articleType": ["Dresses"],
  "baseColour": ["Blue"],
  "price": {"min": 50, "max": 200},
  "season": ["All seasons"]
}
```

### 3. Vector Search Engine
- Semantic similarity matching
- Metadata-based filtering
- Adaptive result refinement

### 4. Response Generator
- Context-aware answers
- Product ID inclusion
- Temperature-controlled creativity

---

## 🎨 Architecture Highlights

- **Dynamic Parameter Tuning**: Adjusts temperature and top-p based on query type
- **Fallback Mechanisms**: Progressive filter relaxation for better results
- **JSON Response Parsing**: Robust handling of LLM-generated metadata
- **Error Handling**: Graceful degradation for edge cases

---

## 📝 Notes

This is a course project demonstrating RAG implementation for e-commerce. The chatbot combines:
- LLM routing techniques
- Vector database integration
- Conditional parameter setting
- Contextual information retrieval

---

## 🤝 Contributing

This is an educational project. Feel free to fork and experiment with:
- Different LLM models
- Enhanced filtering logic
- Additional metadata fields
- UI/UX improvements

---

## 📄 License

This project is part of a RAG course assignment.

---

**Built with ❤️ for Fashion Forward Hub**
