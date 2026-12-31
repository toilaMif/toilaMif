<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" width="100%" alt="Nguyen Thanh Trung, AI Engineer: LLM agents, RAG and multimodal search">
</picture>

I build AI systems that find the right evidence before they answer: search over video, RAG with citations, and agents that use tools under clear limits. I am a final-year Computer Science student at the Industrial University of Ho Chi Minh City and an AI Intern at [TechNext Asia](https://technext.asia/).

[Portfolio](https://toilamif.github.io/trungportfolio/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/th%C3%A0nh-trung-nguy%E1%BB%85n-500001382/)

## Featured work

### [Multimodal video event retrieval](https://github.com/toilaMif/AIC_TTVN)

Built with my team for the Ho Chi Minh City AI Challenge 2026. Type a Vietnamese description and find the matching moment in 873 news videos (about 130 hours, 177K keyframes).

<a href="https://github.com/toilaMif/AIC_TTVN">
  <img src="https://raw.githubusercontent.com/toilaMif/AIC_TTVN/main/docs/screenshots/visual-search.png" width="100%" alt="Search results for a Vietnamese query about people cycling on a road">
</a>

- Searches images, speech, on-screen text, objects and captions
- Combines Milvus vector search with PostgreSQL full-text search
- Opens the source video at the matching frame

`OpenCLIP` `Faster-Whisper` `PaddleOCR` `YOLO` `Qwen2.5-VL` `Milvus` `FastAPI` `React`

### Multimodal Lecture RAG, graduation thesis

Ask a question about a Vietnamese lecture video and get an answer that cites the slide, the speech and the timestamp. When the lecture lacks evidence, the system says so. Team of two. [Read the progress report (Vietnamese)](https://toilamif.github.io/bao-cao-lecture-rag/)

<img src="./assets/thesis-architecture.webp" width="100%" alt="System architecture: slides and speech are extracted from a lecture video, aligned by time, indexed, then used to answer questions with sources">

**How it works**

1. Split the video into slides and merge the gradual reveals of one slide
2. Pick how to read each frame: skip it, use PaddleOCR, or use Qwen3-VL
3. Transcribe the speech and align it with the slides by time
4. Search with E5 and BM25, then merge the rankings with RRF
5. Answer with Gemini and cite the sources, or hand hard questions to an agent with ten tools

**What we measured**

| Part | Result |
|---|---|
| Dataset we built | 100 videos, 8,332 labeled frames, 1,200 reviewed questions |
| Frame classifier (SigLIP + MLP) | Macro-F1 0.86 on 13 unseen videos |
| PaddleOCR + Qwen3-VL together | 36% less time than Qwen3-VL alone, 17.7% character error rate on 907 frames |
| Search | Hit@3 0.84 when the question gives a time |

A structured outline of each lecture improved every answering method (BERTScore F1, which measures similarity to reference answers, not correctness):

| Method | Without outline | With outline |
|---|---|---|
| RAG | 0.68 | 0.74 |
| Agent | 0.71 | 0.78 |
| Agent + rule-based router | 0.64 | **0.78** |

`SigLIP` `PyTorch` `PaddleOCR` `Qwen3-VL` `Faster-Whisper` `SQLite FTS5` `Gemini` `FastAPI` `React`

## More projects

| Project | What it does | Built with |
|---|---|---|
| [YouTube summarization and Q&A](https://github.com/toilaMif/YouTube-Video-Summarization-and-Question-Answering-using-Retrieval-Augmented-Generation) | Splits a lecture into topics, summarizes it and answers with timestamps | PhoBERT, BGE-M3, Qwen |
| [Vietnamese history NLI](https://github.com/toilaMif/NLI) | Decides whether one historical statement supports, contradicts or is neutral to another | TensorFlow, PyTorch, BiLSTM with attention |
| [Chest X-ray classification](https://github.com/toilaMif/X-ray-classification-COVID-19_PNEUMONIA_NORMAL) | Compares three CNNs on COVID-19, pneumonia and normal images, with Grad-CAM | VGG16, ResNet50, DenseNet169 |
| [IoT parking system](https://github.com/toilaMif/IoT-Automatic-Parking-System) | Runs gates, QR tickets and parking-slot detection, with web and mobile apps | ESP32, YOLO, FastAPI, React, Expo |

## At work

At TechNext Asia I work on AI for sales and operations. The code is private.

- **Sales agents on Odoo** that advise customers in chat, draft orders and hand off to staff
- **A LangGraph procurement agent** that asks for missing details and waits for human approval
- **An MCP server** that lets several coding agents share one skill library

## Tools I use

| Area | Tools |
|---|---|
| **LLMs and agents** | LangGraph, MCP, Claude API, Gemini API, RAG, tool calling |
| **ML, vision and language** | PyTorch, TensorFlow, Scikit-learn, OpenCV, Hugging Face |
| **Search and data** | Milvus, FAISS, PostgreSQL, SQLite FTS5 |
| **Apps and deployment** | Python, JavaScript, FastAPI, React, Docker, Cloudflare Workers, Odoo |
