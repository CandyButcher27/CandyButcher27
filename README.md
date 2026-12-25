<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&duration=3000&pause=1000&color=58A6FF&center=true&vCenter=true&width=600&lines=332M+legal+LLM%2C+pretrained+from+scratch;Quant+papers+in%2C+backtested+code+out;Deterministic+PDF+chunking+for+RAG;Memory+and+tools+for+coding+agents;CS+%2B+Physics+%40+BITS+Pilani" alt="Language models, retrieval, and tools for coding agents" />
</p>

# Aryaman Srivastava

I work on language models and the systems around them: pretraining, retrieval, evaluation, and tools for coding agents. CS + Physics at BITS Pilani, Hyderabad.

<p align="center">
  <img src="https://github-readme-stats-theta-khaki-13.vercel.app/api?username=CandyButcher27&show_icons=true&theme=github_dark&hide_border=true&include_all_commits=true&count_private=true" alt="GitHub stats and rank" height="165" />
  <img src="https://github-readme-stats-theta-khaki-13.vercel.app/api/top-langs/?username=CandyButcher27&layout=compact&theme=github_dark&hide_border=true&langs_count=6" alt="Most used languages" height="165" />
</p>

## Projects

**[legal-slm](https://github.com/CandyButcher27/legal-slm)**: a 332M-parameter language model for Indian law, pretrained from scratch on 12 billion tokens. Built as part of a team. The repo covers the whole pipeline: corpus, deduplication, decontamination, tokenizer, training and evaluation. On held-out Indian legal text it scores 30.9% better in bits per byte than the best of five comparison models, including Qwen2.5-0.5B. On general web text it scores worst of the six.

**[PapertoCode](https://github.com/CandyButcher27/PapertoCode)**: reads a quantitative finance paper from arXiv, writes code for one of its strategies, backtests it, and compares the result with the paper's reported numbers. The harness computes the metrics, not the LLM, and checks for look-ahead. Early results: 6 strategies from 2 papers, with every reported metric within 20% on 3 of the 5 that passed.

**[DocStruct](https://github.com/CandyButcher27/DocStruct)**: local, deterministic PDF chunking for RAG, with no LLM or model calls. It detects page layout first, then chunks along section, table and figure boundaries. Benchmarked against 8 other chunkers on 3,558 OHR-Bench questions: first when relevance is judged by text span, second by region, sixth by page.

**[mimi](https://github.com/CandyButcher27/mimi)**: project memory for coding agents. It stores only what the code can't tell them, such as past bugs, decisions and rejected options, as markdown in your repo. No server, database or dependencies.

**[candy-skills](https://github.com/CandyButcher27/candy-skills)**: my Claude Code plugin marketplace. It ships mimi, plus vera (tries to break a change before you push it), [scrappy](https://github.com/CandyButcher27/scrappy) (web scraping that checks its own results) and [pixi](https://github.com/CandyButcher27/pixi) (frontends built from measured design references).

**[gpt-automation](https://github.com/CandyButcher27/gpt-automation)**: ask ChatGPT from the terminal, Claude Code or any MCP client, through your own signed-in Chrome. No API key. Handles follow-ups, file uploads and parallel runs, and recovers when a tab freezes.

**[Neurax-CoFounders](https://github.com/CandyButcher27/Neurax-CoFounders)**: splits a product spec into tasks, matches them to people using their resumes, and runs each with its own agent. First place, Neurax Hackathon.

## Open source

**[steipete/oracle](https://github.com/steipete/oracle/pull/700)**: stopped browser runs from hanging when the ChatGPT tab freezes. A watchdog now ends the wait, so the session can be picked up again. Merged.

## For fun

[kindle-breakin](https://github.com/CandyButcher27/kindle-breakin): a jailbroken Kindle as an e-ink dashboard for AI usage

[hinge-automation](https://github.com/CandyButcher27/hinge-automation): what it sounds like

## Stack

Python, PyTorch, Hugging Face Transformers, FAISS, FastAPI, Pydantic, MCP

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CandyButcher27/CandyButcher27/output/github-contribution-grid-snake-dark.svg">
    <img alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/CandyButcher27/CandyButcher27/output/github-contribution-grid-snake.svg">
  </picture>
</p>
