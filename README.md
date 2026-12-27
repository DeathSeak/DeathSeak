<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0d1117,45:1f2a44,100:3b82f6&height=230&section=header&text=Debmalya%20Pyne&fontSize=56&fontColor=ffffff&fontAlignY=50&animation=fadeIn" alt="Debmalya Pyne" width="100%"/>

<p align="center">
  <a href="https://huggingface.co/DeathSeak"><img src="https://img.shields.io/badge/Hugging%20Face-DeathSeak-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"/></a>
  <a href="mailto:debmalyapyne@gmail.com"><img src="https://img.shields.io/badge/Email-debmalyapyne%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,50:3b82f6,100:0d1117&height=3" alt="" width="100%"/>

## About

I'm **Debmalya Pyne** (`@DeathSeak`), an engineering student and independent AI systems builder. I work on **native 2-bit quantization-aware training (QAT)** and **hardware-native GPU/CPU inference engines**: models small enough to run on a laptop and fast enough to feel instant.

<table>
  <tr>
    <td width="33%" valign="top"><b>Model compression</b><br/>Native 2-bit QAT, custom number formats, long-context MoE.</td>
    <td width="33%" valign="top"><b>Inference systems</b><br/>Hand-written CUDA/Triton kernels and SIMD-optimised Rust CPU engines.</td>
    <td width="33%" valign="top"><b>Product engineering</b><br/>Real-time, privacy-first full-stack apps in Rust and TypeScript.</td>
  </tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,50:3b82f6,100:0d1117&height=3" alt="" width="100%"/>

## Featured: Ralph

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/DeathSeak/ralph-runtime">ralph-runtime</a></h3>
      Custom CUDA/Triton + pure-Rust AVX2/AVX-VNNI inference engine for <code>.ralph</code> 2-bit models, with prebuilt Linux/Windows/macOS binaries and an OpenAI-compatible server.
      <ul>
        <li><b>60.2 tok/s</b> decode, <b>1,493 tok/s</b> prefill on a 6 GB RTX 4050</li>
        <li><b>+20%</b> decode speed and <b>-1.2 GB</b> VRAM vs <code>llama.cpp</code> Q2_K</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://huggingface.co/DeathSeak/granite-4.2-8b-ralph-2bit">Granite-4.2-8B Ralph 2-Bit QAT</a></h3>
      A 2.63 GB universally 2-bit QAT 8B model that stays close to BF16 where it counts.
      <ul>
        <li><b>GSM8K 78.70</b>, 99.0% of BF16 (Q2_K: 71.34)</li>
        <li><b>HumanEval 26.22</b>, 2.69x Q2_K (9.76)</li>
        <li><b>WikiText-2 PPL 19.25</b>, lower than BF16</li>
      </ul>
    </td>
  </tr>
</table>

**Next up: Ralph-0.5.** A native 2-bit 1.43B / 368M-active long-context MoE.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,50:3b82f6,100:0d1117&height=3" alt="" width="100%"/>

## Earlier projects

| Project | Stack | Description |
| :-- | :-- | :-- |
| [**Lemma-Job-Tracker**](https://github.com/DeathSeak/Lemma-Job-Tracker) | TypeScript, React, Rust | Privacy-first, zero-knowledge AI job application tracker and prep pipeline. Built for the "Ship To Get Hired" hackathon by GAPPY AI. |
| [**Queue-Cure**](https://github.com/DeathSeak/Queue-Cure) | TypeScript, Rust (Axum, Tokio) | Real-time healthcare queue management over WebSockets. Submission for Queue Cure '26 by Wooble Software. |
| [**A-Small-Dream**](https://github.com/DeathSeak/A-Small-Dream) | JavaScript | Tiny light. Vast night. A gentle exploration through fading memories. |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,50:3b82f6,100:0d1117&height=3" alt="" width="100%"/>

## Core stack

<p>
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA"/>
  <img src="https://img.shields.io/badge/Triton-1f2a44?style=flat-square" alt="Triton"/>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/JAX-5E97F6?style=flat-square&logo=google&logoColor=white" alt="JAX"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
</p>

AVX2 / AVX-VNNI SIMD kernels, TPU FSDP training, 2-bit QAT and custom model formats.

## Contact

Commercial licensing and engineering collaborations: [debmalyapyne@gmail.com](mailto:debmalyapyne@gmail.com) · [Hugging Face](https://huggingface.co/DeathSeak)

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:3b82f6,50:1f2a44,100:0d1117&height=120&section=footer" alt="" width="100%"/>