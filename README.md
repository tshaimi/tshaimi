# Hi, I'm Taha Shaimi

Business Analytics student at Hult International Business School in Boston (BBA, expected Aug 2027). I build AI agents and study when they can be trusted, in particular whether an LLM agent makes the same economically rational choice when it acts through tools as when it is simply asked.

## Featured work

### Multi-agent AI assistant (independent research, 2025 to present)
Live private beta: [astrovision.app](https://astrovision.app)

- Independent research in an open research group that anyone can join, advised by Iyad Ait Hou
- An orchestrator routes each request to specialized sub-agents running on Claude (Anthropic API) with tool calling, connected to 50+ apps
- Rebuilt from fixed n8n workflows into code: TypeScript / Node.js backend with background workers and Python tools
- Long-term memory and knowledge-base retrieval (RAG) with vector embeddings in Supabase PostgreSQL (pgvector), plus a voice agent
- Deployed in production: Dockerized backend on Railway, web app on Vercel
- User-tested with 7 testers; their failures (false task-completion reports, entity-resolution errors, context-window limits) led to a human-in-the-loop approval step before irreversible actions

The source is kept private because it is a live product connected to users' accounts. I am happy to walk through the code on request.

## Machine learning projects

| Project | What it shows | Result |
|---|---|---|
| Federal contract scoring (private, on request) | Team client project (3 students) for an AI consulting firm; I wrote the Python code and models: market analysis of 150 federal awards + win-scoring models | As a team, traced a "perfect" 100% model to leakage from synthetic negatives |
| [food-image-classifier](https://github.com/tshaimi/food-image-classifier) | CNN from scratch vs. MobileNetV2 transfer learning (TensorFlow) on a 225-image dataset | 47% to **88%** test accuracy |
| Westeros survival analysis (private, on request) | K-means archetypes + Kaplan-Meier and Cox proportional hazards (lifelines) on 2,016 characters | Each extra battle raises death hazard 1.09x; C-index 0.63 |
| [nyc-shootings-clustering](https://github.com/tshaimi/nyc-shootings-clustering) | ~24k NYC shooting incidents: feature engineering, PCA, and K-means | 103 features to 26 components (95% variance), 4 incident patterns |
| [household-poverty-classification](https://github.com/tshaimi/household-poverty-classification) | 3 feature-selection methods, 8 tuned classifiers, and a check for household-level leakage | Gradient boosting F1 0.95, ROC AUC 0.98 |
| [fifa-player-rating-prediction](https://github.com/tshaimi/fifa-player-rating-prediction) | 18,207 players, 7 regression models; caught the row number leaking the target | Random forest R² 0.99, RMSE 0.53 |
| [hotel-adr-prediction](https://github.com/tshaimi/hotel-adr-prediction) | Daily-rate prediction on 119,390 bookings: 3 feature-selection methods, 5 regression models | Random forest R² 0.88 |
| [california-housing-experiments](https://github.com/tshaimi/california-housing-experiments) | 3 neural network architectures (Keras); IQR vs. Z-score vs. Isolation Forest outlier removal | Best network MAE ~$36.7k; IQR cut RMSE 0.80 to 0.61 |
| [cat-breed-cnn](https://github.com/tshaimi/cat-breed-cnn) | CNN written from scratch in PyTorch on 12 cat breeds, with a custom dataset wrapper | 2x chance; shows why from-scratch CNNs struggle on small data |

## Tools
Python (pandas, scikit-learn, XGBoost, PyTorch, TensorFlow, lifelines) · SQL · TypeScript / Node.js · Anthropic API · PostgreSQL / pgvector · Docker · Vercel · Railway

## Contact
tahashaimi05@gmail.com
