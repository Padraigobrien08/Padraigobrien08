<h1 align="center">Padraig O'Brien</h1>

<p align="center">
  <a href="https://padraig-obrien.com">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/padraigmobrien/">LinkedIn</a> ·
  <a href="https://padraigobrien00.substack.com/">Substack</a> ·
  <a href="https://x.com/padraigob">X</a>
</p>

Hi, I'm Padraig.

I'm doing an MSc in Artificial Intelligence at the University of Edinburgh, covering NLP, ML Systems, Applied ML, Probabilistic ML, Robotics and Reinforcement Learning. (Sounds like a lot, and it is.)

Before that I spent three years at yieldHUB, an Irish semiconductor test analytics company. I was hired as a Data Scientist and the job gradually turned into AI engineering. It was a small company, so I owned projects end to end: computer vision, ML in production, LLM/RAG/MCP tools over manufacturing data, and a fair bit of full-stack work to make any of it usable. I also consulted on ML and data problems for billion-dollar semiconductor companies.

## How I think about AI systems

Getting an answer out of a model is the easy part. The hard part is knowing whether the answer is any good, so I spend a lot of time on evals, regression gates, traces and failure analysis. I love building cool things, but I need to know they actually work.

If a system can't say "I don't know", I don't trust it. Every repo pinned below has a file listing what it can't do. When I look at someone else's project, that's the first thing I read.

I also like keeping a human in the loop who can check the work. Most of what I've built, at work and on my own, shows where its numbers came from so someone can verify them.

Python is my native language. I've written a lot of TypeScript too, but most of that was AI-generated (responsibly). I find UI/UX really interesting; how a project looks changes how much of it people actually take in.

### What I'm doing now

The MSc has given me a new appreciation for how deep ML systems go, so I've been teaching myself to write PyTorch properly and learning C++.

I'm also trying to keep shipping real code while I'm at university. Right now that's an [open PR to vLLM](https://github.com/vllm-project/vllm/pull/69054) that replaces an environment variable with a proper `--enable-tool-json-retry` CLI flag.

### Try something

- **[nanogpt-pob.dev](https://www.nanogpt-pob.dev/)**: drag a scrubber along a GPT-2 reproduction and watch it cross a target that was written down before the run
- **[pob-rag-chat.xyz](https://pob-rag-chat.xyz/)**: ask a question, then follow the answer back through retrieval, cost and latency
- **[strideiq-lemon.vercel.app](https://strideiq-lemon.vercel.app)**: a year of sample training data, analysed in your browser; no account, no key, nothing to install

I built StrideIQ because I wanted to know why my training had gone backwards. It told me. That's roughly the pattern for everything here.

---

<p align="center"><strong>Looking for research engineering roles and fellowships starting autumn 2027.</strong><br>
Based in Edinburgh for the MSc. Open to London, the US and elsewhere.<br>
If you're building AI systems where reliability matters, I'd like to hear about it.</p>
