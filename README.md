# Hi, I'm Teja 👋

**AI/ML Engineer** · B.Tech Computer Science (AI) @ Manipal Institute of Technology, Bengaluru · CGPA 8.32

I build end-to-end machine learning systems — from raw data and model training to deployed web applications. My focus is on **NLP**, **Computer Vision**, and **RAG pipelines**, with an emphasis on understanding internals rather than relying on high-level abstractions.

Currently seeking **ML/AI internships** for 2026.

---

## 🛠️ Tech Stack

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white)

**ML / DL Frameworks**
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189AB4?style=flat&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)

**NLP & CV**
![NLTK](https://img.shields.io/badge/NLTK-154360?style=flat&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat&logo=huggingface&logoColor=black)

**RAG & Vector DBs**
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=flat&logoColor=white)
![sentence-transformers](https://img.shields.io/badge/sentence--transformers-6C5CE7?style=flat&logoColor=white)

**Deployment & Tools**
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?style=flat&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat&logo=visual-studio-code&logoColor=white)

---

## 🚀 Projects

### 🔍 [Fake Job Posting Detection System](https://github.com/TejaThiriveedhi/fake-job-detection)
Binary classifier that detects fraudulent job postings using XGBoost + TF-IDF on 17,880 real-world listings.
- **ROC-AUC: 0.9862** · 98% overall accuracy · 80% recall on fake class (138/173 detected)
- NLP pipeline: URL/HTML stripping, lemmatization, TF-IDF (5K features, unigrams + bigrams)
- Handled 95:5 class imbalance via `scale_pos_weight` and stratified splitting
- Deployed as a Streamlit app with real-time fraud probability scoring

`XGBoost` `TF-IDF` `NLTK` `scikit-learn` `Streamlit`

---

### 😊 [Facial Emotion Recognition System](https://github.com/TejaThiriveedhi/facial-emotion-recognition)
Transfer learning classifier on FER2013 (35,887 images, 7 emotion classes) comparing EfficientNetB0 vs MobileNetV2.
- **~72% validation accuracy** with EfficientNetB0 — 14% above MobileNetV2 baseline
- Multi-GPU training pipeline (TensorFlow MirroredStrategy, dual T4s) with class-weighted loss
- Grad-CAM++ visualizations for model interpretability
- Deployed as Gradio app with live webcam input and real-time emotion timeline

`TensorFlow` `Keras` `EfficientNetB0` `Grad-CAM++` `Gradio` `Kaggle`

---

### 📄 [DocuMind — RAG Document Q&A System](https://github.com/TejaThiriveedhi/documind) *(In Progress)*
End-to-end RAG pipeline built from scratch without LangChain — to demonstrate internals knowledge.
- PDF ingestion with PyMuPDF, semantic chunking with overlap, vector embeddings via sentence-transformers
- ChromaDB similarity search for top-k chunk retrieval, injected as context into LLM prompts via FastAPI
- Streamlit chat interface with multi-document support, conversation memory, and source attribution
- Targeting deployment on Hugging Face Spaces

`Python` `ChromaDB` `sentence-transformers` `FastAPI` `Streamlit` `PyMuPDF`

---

## 📊 GitHub Stats

<p align="left">
  <img src="https://github-readme-stats.vercel.app/api?username=TejaThiriveedhi&show_icons=true&theme=default&hide_border=true&count_private=true" height="150"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=TejaThiriveedhi&layout=compact&theme=default&hide_border=true" height="150"/>
</p>

---

## 📫 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/teja-thiriveedhi-2358t)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:tejathiriveedhi9@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/TejaThiriveedhi)
