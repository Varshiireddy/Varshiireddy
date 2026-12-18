# Hi, I'm Varshitha Kondeti 👋

**ML Engineer focused on reinforcement learning and LLM post-training.**
I build RL environments, train small language models with GRPO, and care about honest evaluation: learning curves, ablations, and the reward hacks nobody mentions.

📍 Dallas, USA · Open to full-time ML/RL roles and internships · [varshithakondeti3@gmail.com]

---

## 🔨 What I'm building

### [BugFix-Gym](https://github.com/[Varshiireddy]/bugfix-gym) — RL environment for code-fixing agents *(in progress)*
An open-source environment where an LLM fixes bugs injected into real Python libraries, scored by their own test suites.
- Bug injector built on Python's `ast` module (8 bug types, 3 difficulty levels, held-out libraries and bug types)
- Sandboxed test runner with anti-reward-hacking checks (test-file hashing, banned-call scans, hidden tests)
- Trained Qwen2.5 with **GRPO** (Unsloth + TRL) on free Kaggle GPUs: success rate **[X]% → [Y]%** on held-out tasks
- Write-up: [link] · Model: [Hugging Face link] · Demo: [Spaces link]

### [rl-from-scratch](https://github.com/[Varshiireddy]/rl-from-scratch) — PPO and GRPO in plain PyTorch
Single-file implementations with no RL libraries.
- PPO solving CartPole, LunarLander and Pendulum, with results across 3 seeds
- Ablations on advantage normalization, clipping and entropy
- GRPO training a 0.5B model on a verifiable arithmetic task
- Blog post: [The bugs that cost me days](link)

---

## 🧰 Tools I use

**ML / RL:** PyTorch · Gymnasium · Hugging Face Transformers · TRL · Unsloth · PEFT/LoRA · Weights & Biases
**Methods:** PPO · GRPO · SFT · reward design · RL environments · evaluation (pass@k, held-out generalization)
**Engineering:** Python · Git · Linux · pytest · Docker

---

## 📈 Currently

- Building BugFix-Gym version 2: multi-turn agents with tools
- Reading about RL with verifiable rewards and long-horizon agents
- Writing about what I learn: [blog link]

---

## 📫 Reach me

[LinkedIn](https://www.linkedin.com/in/varshitha-kondeti-/) ·  · [Blog](https://stackandstories.substack.com) · [varshithakondeti3@gmail.com]

*Happy to chat about RL environments, reward hacking, or post-training small models.*
