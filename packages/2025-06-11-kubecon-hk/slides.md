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

Abdullah Alamin, Mobile Developer, Solution Delivery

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
        <div text-xs opacity-70>ChatGPT, Gemini, Claude, will learn from your input code, files, pdf,..etc</div>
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
        <div text-sm font-medium>Creativity Lag</div>
        <div text-xs opacity-70>Ideas flow gets effected causing frustration somtimes</div>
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

<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
  </div>
</div>
---

### The Shadow AI Data Leak Problem No One's Talking About
<br>

  <img src="/mImages/screenshot_samsung_data_leak.png" alt="sc" width="600" height="400">

<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
  </div>
</div>
---
layout: center
---
  # Local LLMs

<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
  </div>
</div>

---
clicks: 2
---

<!-- # Ollama

Local LLM on your machine -->

<div class="mt-8 flex flex-col justify-center items-center">
  <div v-click class="flex items-center gap-6">
    <div class="flex items-center justify-center">
      <div>
        <img src="/mImages/ollama_logo.png" alt="sc" width="100" height="100">
      </div>
    </div>
  </div>
  <div
    :class="[ $clicks < 2 ? 'scale-50 opacity-0' : 'scale-100 opacity-100' ]"
    class="text-center"
    transition="all duration-500 ease-in-out">
      <!--  -->
  </div>
</div>

<div v-click class="mt-10 text-center">
  <h3>Ollama</h3>
  <p class="mt-4 text-xl opacity-70">basically a tool that lets you download, run, and interact with large language models (LLMs) directly on your own computer instead of sending data to cloud services</p>
</div>

<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
  </div>
</div>

---

<br>
<img src="/mImages/ollama_logo.png" alt="Ollama logo" width="70" height="70">


<br>
How to start with Ollama?

1. Download Ollama
<br>

2. Select LLM model

3. Run 

<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
  </div>
</div>
---

## Open-source LLMs


<img src="/mImages/ollama_logo.png" style="display:inline;   vertical-align:middle; margin-right:8px;" width="40"> Llama 3.1 (8B) - best all-round local chat & assistant on typical PCs

<img src="/mImages/deepseek_logo.png" style="display:inline;   vertical-align:middle; margin-right:8px;" width="40"> DeepSeek-Coder-V2 (16B) — best for code generation/refactoring  

<img src="/mImages/mistral_logo.png" style="display:inline;   vertical-align:middle; margin-right:8px;" width="40"> Mixtral 8×7B — best for heavier reasoning with good speed  

 <img src="/mImages/qwen_logo.svg" style="display:inline;   vertical-align:middle; margin-right:8px;" width="40"> Qwen2.5-Coder (7B) — best lightweight coder for many languages  
 
 <img src="/mImages/chatgpt_logo.png" style="display:inline;   vertical-align:middle; margin-right:8px;" width="40"> GPT-OSS (20B) - powerful reasoning, agentic tasks, and versatile developer use cases

- **MiniCPM-V 2.6 (8B)** — best local vision (OCR/image QA)

<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
  </div>
</div>
---
clicks: 2
---

<!-- # Ollama

Local LLM on your machine -->

<div class="mt-8 flex flex-col justify-center items-center">
  <div v-click class="flex items-center gap-6">
    <div class="flex items-center justify-center">
      <div>
        <img src="/mImages/ollama_logo.png" alt="sc" width="100" height="100">
      </div>
    </div>
  </div>
  <br>
  <div
    :class="[ $clicks < 2 ? 'scale-50 opacity-0' : 'scale-100 opacity-100' ]"
    class="text-center"
    transition="all duration-500 ease-in-out">
     <img src="/mImages/msty_logo.png" alt="Ollama logo" width="100" height="100">
      
  </div>
</div>

<div v-click class="mt-10 text-center">
  <h3>MSTY</h3>
  <p class="mt-4 text-xl opacity-70">MSTY is another tool to run local LLMs and give but with more capabilities</p>
</div>

<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
  </div>
</div>

---

## 💉 Ollama + MSTY 
<br>
<img src="/mImages/msty_logo.png" alt="Ollama logo" width="50" height="50">
<br>

- Web Access
- Remote models (Claude, OpenAI, Gemini ,,,etc)
- Insert Attachments

- Special prompts
- Personas
- Automate tasks 


<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
  </div>
</div>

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

  <div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
    </div>
  </div>

---

## Tips & Tricks

<br>


- Curser rules cheat sheet

> <h ref="https://cursor.directory/rules">https://cursor.directory/rules</h>

- Think before coding

- No yapping
<br>

<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
  </div>
</div>
---
layout: center
---

## Whats Next?

<br>
<br>
<div v-click>Automation!</div>

<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
  </div>
</div>
---

## Automation Tools

<br>
<br>


<img src="/mImages/msty_logo.png" style="display:inline;   vertical-align:middle; margin-right:8px;" width="70"> MSTY - Automate tasks and files $

<img src="/mImages/langgraph_logo.png" style="display:inline;   vertical-align:middle; margin-right:8px;" width="70"> Langchain & Langraph - python libraries for RAG actions  

 <img src="/mImages/n8n_logo.png" style="display:inline;   vertical-align:middle; margin-right:8px;" width="70"> n8n - drag and drop automation tool 


<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
  </div>
</div>

---
layout: center
---

<img src="/mImages/n8n_flow.png" alt="n8n logo" width="700" height="500">

<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
  </div>
</div>
---

## Usecases

<br>

<li v-click class="insight-banner flex items-center gap-3 rounded-lg px-6 py-3">
    <div i-carbon:idea text-yellow-300 text-2xl />
    <span text-lg>  Developer: less promoting, less copy &paste, less dev time</span></li>

<li v-click class="insight-banner flex items-center gap-3 rounded-lg px-6 py-3">
    <div i-carbon:idea text-yellow-300 text-2xl />
    <span text-lg>  Product/Business Team: write clear user story based on project BRD (context)</span></li>

<li v-click class="insight-banner flex items-center gap-3 rounded-lg px-6 py-3">
    <div i-carbon:idea text-yellow-300 text-2xl />
    <span text-lg>  DevOps: Make security checks & code vaulrnabilities, write better release notes/logs </span></li>

<li v-click class="insight-banner flex items-center gap-3 rounded-lg px-6 py-3">
    <div i-carbon:idea text-yellow-300 text-2xl />
    <span text-lg>  Finance: reconciliations, invoice parsing, budget Q&A, chat with charts and sheets </span></li>

<li v-click class="insight-banner flex items-center gap-3 rounded-lg px-6 py-3">
    <div i-carbon:idea text-yellow-300 text-2xl />
    <span text-lg>  HR: Job discription drafting, policy Q&A, screening helpers </span></li>

<li v-click class="insight-banner flex items-center gap-3 rounded-lg px-6 py-3">
    <div i-carbon:idea text-yellow-300 text-2xl />
    <span text-lg>  Procurement: RFQ/RFP drafting, vendor comparison, contract diff</span></li>

<br>

  <div>
   <p>
   <h6> *Remember don't be like Samsung </h6>
   </p>
  </div>

<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
  </div>
</div>
---
layout: center
---


<br>
  <p text-xl  italic>
    AI is an enabling layer that can be used to improve everything
  </p>
  <br>

<footer mt-3 op-70>— Jeff Bezos</footer>


---
layout: center
---

## Guess The Common

---
clicks: 9
---

<ul>
  <li v-click="1" :class="$clicks === 8 ? 'opacity-40' : ''">Gmail</li>
  <li v-click="2" :class="$clicks === 8 ? 'opacity-40' : ''">Google Maps</li>
  <li v-click="3" :class="$clicks === 8 ? 'opacity-40' : ''">AWS (Amazon Web Services)</li>
  <li v-click="4" :class="$clicks === 8 ? 'opacity-40' : ''">Slack</li>
  <li v-click="5" :class="$clicks === 8 ? 'opacity-40' : ''">Twitter Hashtags</li>
  <li v-click="6" :class="$clicks === 8 ? 'opacity-40' : ''">LinkedIn Endorsements</li>
  <li v-click="7" :class="$clicks === 8 ? 'opacity-40' : ''">Facebook Chat and Like Button</li>
  <li v-click="8" :class="$clicks === 8 ? 'opacity-40' : ''">Google Chat → Google Meet </li>
</ul>

<div v-click="9" mt-6 transition-all :class="$clicks < 8 ? 'opacity-0 scale-95' : 'opacity-100 scale-100'">
  <div text-center text-xl font-bold>
    All were internal side projects went popular
  </div>
</div>


---

<div flex>
  <div flex-1>
    <div mt-50 />
    <div text="[48px]">
      Thank you
    </div>
    
  <div text="[14px]">
      Abdullah Alamin
      <br>
      Mobile Developer
      <br>
      Soltution Deliviry
  </div>

  </div>
  <div text-sm text="zinc-300" text-right flex flex-col gap-3 mt-3>
    <div>
      Slides open sourced at <a href="https://github.com/abodamin/talks-slidev/tree/main"><div inline-block mr-1 translate-y-0.8 i-ri:github-fill />https://github.com/abodamin/talks-slidev/tree/main</a>
    </div>
    <div>
      Slides built on top of <a href="https://sli.dev"><div inline-block mr-1 translate-y-0.8 i-logos:slidev />sli.dev</a>
    </div>
    <div self-end mt-16 translate-x-6>
      <img src="/mImages/my_qr_code.png" w-50 />
    </div>
  </div>
</div>

<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/mImages/tasheer_white_logo.svg" h-13 translate-y-4>
  </div>
</div>

<!-- 
https://cursor.directory/rules
 -->