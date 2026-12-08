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

### [cat-breed-cnn](https://github.com/tshaimi/cat-breed-cnn)
A convolutional neural network built from scratch in PyTorch to classify 12 cat breeds from the Oxford-IIIT Pet dataset, with a custom dataset wrapper and a comparison of learning rate, dropout and batch size settings.

## Other machine learning projects
- **Government contract scoring** (client project for an AI consulting firm, technical lead): scikit-learn pipeline comparing logistic regression, random forest and XGBoost; traced near-perfect accuracy to data leakage from synthetic negative samples
- **Hotel booking price prediction**: 119,390 bookings, 7 models from linear regression to LightGBM, with feature selection and leakage checks
- **Airbnb pricing and demand**: full pipeline on 100,000+ Paris listings
- **Dimensionality reduction and clustering**: PCA and K-means

## Tools
Python (pandas, scikit-learn, XGBoost, PyTorch) · SQL · TypeScript / Node.js · Anthropic API · PostgreSQL / pgvector · Docker · Vercel · Railway

## Contact
tahashaimi05@gmail.com
