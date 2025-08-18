---
layout: center
highlighter: shiki
css: unocss
colorSchema: dark
transition: fade-out
title: Taming Dependency Chaos for LLM in K8S
exportFilename: KubeCon HK 2025.06 - Taming Dependency Chaos for LLM in K8S
lineNumbers: false
drawings:
  persist: false
mdc: true
clicks: 0
preload: false
glowSeed: 229
routerMode: hash
---

<div translate-x--14>

<h1>
  Better Artificial Intelligence 
</h1>

Abdullah Alamin, Mobile Developer/AI, Solution Delivery

</div>

<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
  </div>
</div>


---
layout: intro
class: px-35
glowSeed: 205
---

# What's wrong with AI?

<span><div v-click>Seriously..</div></span>

<div mt-6 />

<div grid grid-cols-3 gap-3 h-75>

<v-clicks>

<div border="2 solid white/5" rounded-lg overflow-hidden bg="white/5" backdrop-blur-sm h-full>
  <div flex items-center bg="white/10" backdrop-blur px-3 py-2 rounded-md>
    <div i-carbon:warning-alt text-amber-300 text-sm mr-2 />
    <div font-semibold>
      Trust Issue
    </div>
  </div>
  <div px-4 py-3>
    <div flex flex-col gap-3>
      <div>
        <div text-sm font-medium>Privacy Policy</div>
        <div text-xs opacity-70>ChatGPT, Gemini, Claude, will learn from your input</div>
      </div>
      <div>
        <div text-sm font-medium>Novelty & Ownership</div>
        <div text-xs opacity-70>Do we own the input (code) ? </div>
      </div>
    </div>
  </div>
</div>

<div border="2 solid white/5" rounded-lg overflow-hidden bg="white/5" backdrop-blur-sm h-full>
  <div flex items-center bg="white/10" backdrop-blur px-3 py-2 rounded-md>
    <div i-carbon:warning-alt text-amber-300 text-sm mr-2 />
    <div font-semibold>
      Miss Understanding
    </div>
  </div>
  <div px-4 py-3>
    <div flex flex-col gap-3>
      <div>
        <div text-sm font-medium>Lack of Context</div>
        <div text-xs opacity-70>It doesn't understand the whole project</div>
      </div>
      <div>
        <div text-sm font-medium>Creativity effected</div>
        <div text-xs opacity-70>Ideas flow gets effected causing frustration</div>
      </div>
    </div>
  </div>
</div>

<div border="2 solid white/5" rounded-lg overflow-hidden bg="white/5" backdrop-blur-sm h-full>
  <div flex items-center bg="white/10" backdrop-blur px-3 py-2 rounded-md>
    <div i-carbon:warning-alt text-amber-300 text-sm mr-2 />
    <div font-semibold>
      No Actions
    </div>
  </div>
  <div px-4 py-3>
    <div flex flex-col gap-3>
      <div>
        <div text-sm font-medium>It Just Talks</div>
        <div text-xs opacity-70>ChatGPT can't access your terminal/enviroment</div>
      </div>
      <div>
        <div text-sm font-medium>Less Productivity</div>
        <div text-xs opacity-70>Less actions, less productivity, more copy and paste</div>
      </div>
    </div>
  </div>
</div>

</v-clicks>

</div>

<div v-click mt-6 flex justify-center>
  <div
    border="2 solid white/5" bg="white/5" backdrop-blur-sm
    rounded-lg px-6 py-3 flex items-center gap-3
  >
    <div i-carbon:idea text-yellow-300 text-2xl />
    <span text-lg>How to overcome all this?</span>
  </div>
</div>


---
layout: intro
class: px-35
glowSeed: 205
---

---
layout: center
---
  # Local LLMs
---


## Ollama

<br>
<img src="/mImages/ollama_logo.png" alt="Ollama logo" width="70" height="70">


<br>
Ollama is a tool to run LLM models locally 

1. Download Ollama
<br>

2. Select LLM model
3. MSTY / LM Studio 


---

## Models

<br>


<img src="/mImages/ollama_logo.png" style="display:inline;   vertical-align:middle; margin-right:8px;" width="40"> Llama 3.1 (8B) - best all-round local chat & assistant on typical PCs

<img src="/mImages/deepseek_logo.png" style="display:inline;   vertical-align:middle; margin-right:8px;" width="40"> DeepSeek-Coder-V2 (16B) — best for code generation/refactoring  

<img src="/mImages/mistral_logo.png" style="display:inline;   vertical-align:middle; margin-right:8px;" width="40"> Mixtral 8×7B — best for heavier reasoning with good speed  

 <img src="/mImages/qwen_logo.svg" style="display:inline;   vertical-align:middle; margin-right:8px;" width="40"> Qwen2.5-Coder (7B) — best lightweight coder for many languages  
 
 <img src="/mImages/chatgpt_logo.png" style="display:inline;   vertical-align:middle; margin-right:8px;" width="40"> GPT-OSS (20B) - powerful reasoning, agentic tasks, and versatile developer use cases

- **MiniCPM-V 2.6 (8B)** — best local vision (OCR/image QA)


---

## 💉 Ollama + MSTY 
<br>
<img src="/mImages/msty_logo.png" alt="Ollama logo" width="50" height="50">
<br>

- Insert Attachments
- Network access
- Remote models (claude, OpenAI, Gemini ,,,etc)
- Personas
- Special prompts
- Automate tasks 

---


## Vibe Coding + Ollama 💻

<br>

>VSCode + cline/cursor plugins 

- Download VS code 

- Add Cline/Cursor as plugin

- Connect to localhost:11434 

 <br>

<div v-click class="insight-banner flex items-center gap-3 rounded-lg px-6 py-3">
    <div i-carbon:idea text-yellow-300 text-2xl />
    <span text-lg> Vibe code privatly on your machine</span>
  </div>


---

## Tips & Tricks

<br>

> Code prompts 

- Curser rules cheat sheet

- Think before coding

- No yapping
<br>


---
layout: center
---

## Whats Next?

<br>
<br>
<div v-click>Automation!</div>


---

## Automation Tools

<br>
<br>


<img src="/mImages/msty_logo.png" style="display:inline;   vertical-align:middle; margin-right:8px;" width="70"> MSTY - automate tasks and files (premiume)

<img src="/mImages/langgraph_logo.png" style="display:inline;   vertical-align:middle; margin-right:8px;" width="70"> Langchain & Langraph - python libraries for RAG actions  

 <img src="/mImages/n8n_logo.png" style="display:inline;   vertical-align:middle; margin-right:8px;" width="70"> n8n - open source automation tool 



---
layout: center
---

<img src="/mImages/n8n_flow.png" alt="n8n logo" width="700" height="500">


---

## Usecases

<br>

<li v-click class="insight-banner flex items-center gap-3 rounded-lg px-6 py-3">
    <div i-carbon:idea text-yellow-300 text-2xl />
    <span text-lg>  Product Manager: write clear user story </span></li>

<li v-click class="insight-banner flex items-center gap-3 rounded-lg px-6 py-3">
    <div i-carbon:idea text-yellow-300 text-2xl />
    <span text-lg>  DevOps: Security checks &vaulrnabilities, write better release notes/logs </span></li>

<li v-click class="insight-banner flex items-center gap-3 rounded-lg px-6 py-3">
    <div i-carbon:idea text-yellow-300 text-2xl />
    <span text-lg>  Finance: reconciliations, invoice parsing, budget Q&A </span></li>

<li v-click class="insight-banner flex items-center gap-3 rounded-lg px-6 py-3">
    <div i-carbon:idea text-yellow-300 text-2xl />
    <span text-lg>  HR: JD drafting, policy Q&A, screening helpers </span></li>

<li v-click class="insight-banner flex items-center gap-3 rounded-lg px-6 py-3">
    <div i-carbon:idea text-yellow-300 text-2xl />
    <span text-lg>  Procurement: RFQ drafting, vendor comparison, contract diff</span></li>

<br>


---
layout: center
---


<br>
  <p text-xl  italic>
    <h2> “AI is an enabling layer that can be used to improve everything” </h2>
  </p>
  <br>

<footer mt-3 op-70>— Jeff Bezos</footer>


---

<div flex>
  <div flex-1>
    <div mt-50 />
    <div text="[48px]">
      Thank you
    </div>
  </div>
  <div text-sm text="zinc-300" text-right flex flex-col gap-3 mt-3>
    <div>
      Slides open sourced at <a href="https://github.com/BaizeAI/talks"><div inline-block mr-1 translate-y-0.8 i-ri:github-fill />github.com/BaizeAI/talks</a>
    </div>
    <div>
      Slides built on top of <a href="https://sli.dev"><div inline-block mr-1 translate-y-0.8 i-logos:slidev />sli.dev</a>
    </div>
    <div self-end mt-16 translate-x-6>
      <img src="/slide_qr.png" w-50 />
    </div>
  </div>
</div>

<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/KubeCon.svg" h-20 translate-y-4>
  </div>
</div>
