![Jawad Ahmad — AI Engineer, Agentic AI and Computer Vision](./jawad-ahmad.svg)

<p align="center">
  Peshawar, Pakistan &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/jawad-ahmad-/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:jawadahmad555777@gmail.com">Email</a>
</p>

I’m Jawad Ahmad, an AI engineer building tool-using agents, retrieval-augmented generation (RAG) systems, and computer vision models. My projects range from a Gmail agent that drafts replies for human review to an AI tutor that cites students’ course materials.

I evaluate LLMs, RAG pipelines, and agents by checking what they retrieve, how well their answers match the evidence, and which actions they take. To keep workflows reliable and efficient, I test fallbacks, prevent duplicate actions during retries, run independent tasks in parallel, and track end-to-end latency.

## Featured work

### [Gmail Triage Agent](https://github.com/Jawad-Emre/Email-Agent/tree/main/Email%20Agent) · Independent project

I built a LangGraph workflow that classifies incoming email and chooses whether to draft a reply, flag the message for review, or leave it in the inbox. A Supabase ledger helps prevent duplicate drafts during retries. Only the user can send a reply.

**What the evaluation revealed.** On 156 manually annotated emails, routing accuracy reached **94.9%**, but precision on rare review flags was only **25%**. That gap is why I measure individual actions alongside overall accuracy.

[Architecture](https://github.com/Jawad-Emre/Email-Agent/blob/main/Email%20Agent/screenshots/email_agent_architecture.png) · [Evaluation script](https://github.com/Jawad-Emre/Email-Agent/blob/main/Email%20Agent/scripts/evaluate_annotation_dataset.py) · [Tests](https://github.com/Jawad-Emre/Email-Agent/blob/main/Email%20Agent/tests/test_evaluation_runner.py)

### [Scene Classification with Pretrained CNNs](https://github.com/Jawad-Emre/Transfer-Learning) · Computer vision

I compared VGG16, ResNet50, and EfficientNetB0 on six outdoor scene categories. I used validation results to select a frozen or fine-tuned checkpoint for each model, then evaluated all three on the same 3,000 held-out images.

| Model | Test accuracy | Macro F1 |
| :--- | ---: | ---: |
| **ResNet50** | **92.70%** | **92.86%** |
| EfficientNetB0 | 92.57% | 92.75% |
| VGG16 | 91.97% | 92.12% |

Only four correct predictions separated the top two models. A more useful finding was where they struggled: **116 of ResNet50’s 219 errors** involved confusing glaciers with mountains.

[Experiment notebook](https://github.com/Jawad-Emre/Transfer-Learning/blob/main/vgg16-vs-resnet50-vs-efficientnetb0.ipynb) · [Confusion matrices](https://github.com/Jawad-Emre/Transfer-Learning/blob/main/confusion-matrices.png)

### [EduMind AI](https://edumind-ai-adaptive-learning.vercel.app/) · Final-year team project

I built the retrieval pipeline for a tutor that answers questions using a student’s own course materials. It combines vector similarity with keyword overlap, restricts retrieval to the selected subject, and shows sources alongside answers. I also worked with teammates to incorporate topic mastery into study recommendations.

[Open the live demo](https://edumind-ai-adaptive-learning.vercel.app/)

## More projects

| Project | What I explored |
| :--- | :--- |
| [LangGraph notebooks](https://github.com/Jawad-Emre/LangGraph) | [Fault recovery](https://github.com/Jawad-Emre/LangGraph/blob/main/fault_tolerance.ipynb), [human review](https://github.com/Jawad-Emre/LangGraph/blob/main/HITL.ipynb), and [multi-agent routing](https://github.com/Jawad-Emre/LangGraph/blob/main/multi_agent.ipynb) |
| [Skin Lesion Segmentation](https://github.com/Jawad-Emre/Skin-Lesion-Segmentation-Unet) | U-Net and Otsu thresholding on dermoscopic images, with visual analysis of segmentation errors |
| [DevTriage Agent](https://github.com/Jawad-Emre/DevTriage-Agent) | A Streamlit prototype that simulates documentation retrieval and routes low-confidence cases to a human reviewer |

## Background

**BS in Computer Science** · Islamia College University Peshawar · 2026 · CGPA 3.63/4.00  
**AI and Machine Learning Training** · KPITB and UET Mardan · 144 hours

**Tools I use**  
Agents and retrieval — Python, LangGraph, LangChain, Pinecone, ChromaDB  
Computer vision — TensorFlow, Keras, OpenCV, scikit-learn  
Backend and testing — FastAPI, PostgreSQL, Supabase, Docker, pytest, GitHub Actions
