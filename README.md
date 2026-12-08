# Hi, I'm Taha Shaimi

Business Analytics student at Hult International Business School in Boston (BBA, expected Aug 2027). I build AI agents and study when they can be trusted, in particular whether an LLM agent makes the same economically rational choice when it acts through tools as when it is simply asked.

## Featured work

### Multi-agent AI assistant (independent research, 2025 to present)
Live private beta: [astrovision.app](https://astrovision.app)

- An orchestrator routes each request to specialized sub-agents running on Claude (Anthropic API) with tool calling, connected to 50+ apps
- Rebuilt from fixed n8n workflows into code: TypeScript / Node.js backend with background workers and Python tools
- Long-term memory and knowledge-base retrieval (RAG) with vector embeddings in Supabase PostgreSQL (pgvector), plus a voice agent
- Deployed in production: Dockerized backend on Railway, web app on Vercel
- User-tested with 7 testers; their failures (false task-completion reports, entity-resolution errors, context-window limits) led to a human-in-the-loop approval step before irreversible actions
- Guided by a PhD researcher in AI

The source is kept private because it is a live product connected to users' accounts. I am happy to walk through the code on request.

## Machine learning projects

| Project | What it shows | Result |
|---|---|---|
| [food-image-classifier](https://github.com/tshaimi/food-image-classifier) | CNN from scratch vs. MobileNetV2 transfer learning (TensorFlow) on a 225-image dataset | 47% to **88%** test accuracy |
| [westeros-survival-analysis](https://github.com/tshaimi/westeros-survival-analysis) | K-means archetypes + Kaplan-Meier and Cox proportional hazards (lifelines) on 2,016 characters | Each extra battle raises death hazard 1.09x; C-index 0.63 |
| [household-poverty-classification](https://github.com/tshaimi/household-poverty-classification) | 3 feature-selection methods, 8 tuned classifiers, and a check for household-level leakage | Gradient boosting F1 0.95, ROC AUC 0.98 |
| [cat-breed-cnn](https://github.com/tshaimi/cat-breed-cnn) | CNN written from scratch in PyTorch on 12 cat breeds, with a custom dataset wrapper and hyperparameter comparison | 2x chance; documents why from-scratch CNNs struggle on small data |

Also: a government contract scoring model for an AI consulting firm (client project, technical lead), where I traced near-perfect accuracy to data leakage from synthetic negative samples; hotel daily-rate prediction on 119,390 bookings; and Airbnb pricing on 100,000+ Paris listings.

## Tools
Python (pandas, scikit-learn, XGBoost, PyTorch, TensorFlow) · SQL · TypeScript / Node.js · Anthropic API · PostgreSQL / pgvector · Docker · Vercel · Railway

## Contact
tahashaimi05@gmail.com
