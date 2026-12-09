<a href="https://github.com/marceloch2"><img src="assets/hero.svg" alt="Marcelo Carneiro: on-device AI, mobile, desktop, full-stack" width="100%" /></a>

<p>
<a href="https://stackoverflow.com/users/story/3878574"><img src="https://img.shields.io/badge/STACK_OVERFLOW-000?style=for-the-badge&logo=stackoverflow&logoColor=ff3d00" /></a>
<img src="https://img.shields.io/badge/LOCAL_AI-STUDYING-6dffb3?style=for-the-badge&labelColor=000" />
<img src="https://komarev.com/ghpvc/?username=marceloch2&style=for-the-badge&color=ff3d00&label=VISITORS" />
</p>

<a href="https://marceloch2.github.io/local-ai-chat/"><img src="assets/chat.svg" alt="Talk to my local AI: chat, vision and voice running in your browser. Click to open." width="100%" /></a>

> **▶ [Talk to my local AI](https://marceloch2.github.io/local-ai-chat/)**: pick a small model and it runs inside your browser tab. **Talk to it** 🎤 (Whisper turns your voice into text) and **it talks back** 🔊 (Kokoro in English, Piper in Dutch and Portuguese). It can also describe images. Nothing you type, say or show leaves the tab. GitHub READMEs can't run code, so the box above is a preview; click it to open.

---

```ts
const marcelo = {
  location:   "Haarlem, Netherlands 🇳🇱",
  role:       "Software engineer — mobile, desktop & full-stack",
  focus:      ["On-device LLMs", "Edge inference", "React Native", "Electron"],
  studying:   ["Quantization (GGUF / AWQ)", "ExecuTorch", "Small LMs (Qwen, Llama)", "On-device diffusion", "RAG"],
  principle:  "If it can run locally, it should run locally.",
  hours:      "🌙 mostly nocturnal",
};
```

<img src="assets/h-lab.svg" alt="Local AI Lab" height="64" />

> Everything runs on the device: no server, no API keys, no user text leaving the phone.

| Experiment | What it does | Stack |
| --- | --- | --- |
| 💬 **[local-ai-chat](https://marceloch2.github.io/local-ai-chat/)** | Chat, vision, speech-to-text and text-to-speech, 100% in your browser | wllama · Transformers.js · Whisper · Kokoro · Piper |
| 🧠 **On-device AI core** | Reusable engine for offline AI apps: model tiers, task pipelines, prompts | React Native · ExecuTorch · TypeScript |
| ✍️ **Small LMs on phones** | Qwen 3 0.6B writing text entirely on the handset | ExecuTorch · Qwen |
| 🎨 **Pocket diffusion** | SDXS-512 image generation without a GPU server | SDXS · CLIP |
| 👁️ **Vision tutoring** | A vision model reads a hand-drawn whiteboard and writes hints | VLMs · RN Skia |
| 🖥️ **Local LLM tinkering** | Running and benchmarking open models at home | llama.cpp · Ollama · text-generation-webui |
| 🐋 **Reading the giants** | Studying frontier open-weight architectures | DeepSeek-V3 (MoE / MLA) |

### 🗄️ Model zoo

```console
marcelo@haarlem:~$ ollama list
NAME                     SIZE      WHERE IT RUNS        WHY
qwen3:0.6b               ~0.5 GB   📱 phone (ExecuTorch) captions, hints, rewriting
llama3.2:1b              ~1.3 GB   📱 phone / 💻 laptop   small-model baselines
small vision LM          ~1-2 GB   📱 phone              reading handwriting & whiteboards
sdxs-512                 ~1 GB     📱 phone              images without a GPU server
whisper-base             ~77 MB    🌐 browser (ONNX)      hearing you: speech → text
kokoro-82m               ~92 MB    🌐 browser (ONNX)      talking back: text → speech
deepseek-v3              671B MoE  📖 paper + code       learning MoE & MLA

marcelo@haarlem:~$ curl api.openai.com
curl: (7) not needed — inference is local ✔
```

### 📈 Currently leveling up

```text
On-device inference (ExecuTorch)   ████████████████░░░░  80%
Quantization (GGUF · AWQ · int4)   ██████████████░░░░░░  70%
Small LMs: prompting & eval        █████████████░░░░░░░  65%
On-device diffusion                ██████████░░░░░░░░░░  50%
RAG & local embeddings             █████████░░░░░░░░░░░  45%
Mixture-of-Experts internals       ██████░░░░░░░░░░░░░░  30%
```

<img src="assets/h-shipped.svg" alt="Shipped" height="64" />

<table>
<tr>
<td width="50%" valign="top">

### ⚓ [Ancorio](https://ancorio.app)
Desktop app. Installers in [`ancorio-releases`](https://github.com/marceloch2/ancorio-releases).

</td>
<td width="50%" valign="top">

### 🏠 [Homecut](https://homecut.app)
Desktop app. Installers in [`homecut-releases`](https://github.com/marceloch2/homecut-releases).

</td>
</tr>
</table>

<img src="assets/h-toolbox.svg" alt="Toolbox" height="64" />

**AI / ML**<br/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/ExecuTorch-0d1117?style=for-the-badge&logo=pytorch&logoColor=EE4C2C" />
<img src="https://img.shields.io/badge/llama.cpp-0d1117?style=for-the-badge&logo=meta&logoColor=white" />
<img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" />
<img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/Pinecone-0d1117?style=for-the-badge&logo=pinecone&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />

**Mobile & Desktop**<br/>
<img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white" />
<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" />
<img src="https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white" />

**Web & Backend**<br/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Vue-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Nx-143055?style=for-the-badge&logo=nx&logoColor=white" />
<img src="https://img.shields.io/badge/AWS_Amplify-FF9900?style=for-the-badge&logo=awsamplify&logoColor=white" />
<img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/marceloch2/marceloch2/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/marceloch2/marceloch2/output/github-snake.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/marceloch2/marceloch2/output/github-snake-dark.svg" width="100%" />
</picture>

---

<p align="center"><b>BUILT AT NIGHT IN HAARLEM 🦉 · IF IT CAN RUN LOCALLY, IT SHOULD RUN LOCALLY.</b></p>
