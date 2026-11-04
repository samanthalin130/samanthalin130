## Samantha Lin

**AI Product Designer & Creative Technologist** 
I design AI systems that people can trust, and I engineer them myself.

My approach bridges clinical psychology, human-computer interaction (HCI), and AI engineering. Spending four years in clinical support highlighted a critical gap in how we build technology: **individuals experiencing distress or operating with low cognitive bandwidth often struggle to vocalize what they are experiencing. Even when they can, they cannot reliably navigate complex decision trees to find what will help them.** 

Most software gets this backward, presenting menus exactly when cognitive load is already maxed out. My niche is integrating this understanding into AI design. I leverage AI to shoulder the cognitive burden, creating systems that adapt to how people actually process information under stress. Whether I am designing conversational AI, software interfaces, or multi-sensory environments, my goal is a people-first architecture: systems that transparently show their reasoning and ask for permission before acting. I recently formalized this approach with an M.A. in Human Interaction and Artificial Intelligence at Elisava in Barcelona.

### What I've Built

**[AuraPod AI](https://github.com/samanthalin130/aurapod-ai)** · [Case Study](https://samanthalin.vercel.app/)
*An intelligent multi-sensory emotional regulation system and physical booth.*
A spoken or typed check-in is read zero-shot by Gemini onto the PAD affect model. A deterministic weighted-Euclidean resolver maps those coordinates to one of ten regulatory states, executing five minutes of coordinated light, spatial sound, guided breathing, and scent.
*   **0-to-1 Execution:** Built solo end-to-end: UX research, affect modeling, prompt architecture, backend, frontend, hardware integration, and evaluation protocol. 
*   **Validation:** Grounded in a systematic review of 104 peer-reviewed sources and run live at the Elisava graduate exhibition, gathering physiological ROI from 40+ first-time users.
*   **The Design Problem:** A language model that misreads you is usually just bad autocomplete. But for a system designed to regulate a user's state, a wrong read is a breach of trust. The AI's estimate is probabilistic, but the system's execution must be strictly deterministic.

**[crown-focus-logger](https://github.com/samanthalin130/crown-focus-logger)**
*Independent EEG research for the GFT Digital Innovation Lab.*
Records focus, calm, and five-band EEG data from a Neurosity Crown headset to CSV. Features a robust mock mode so the data pipeline is testable without hardware. This establishes the data-collection baseline for ongoing research into how consumer EEG can power adaptive, accessible interfaces.

### How I Work

**End-to-End Prototyping**
I build what I design. I bridge the gap between theoretical UX and applied engineering by building functional prototypes that run locally or on real hardware in front of real users, rather than relying on static mockups.

**Agentic AI Workflows**
I leverage agentic AI workflows and LLM tooling to dramatically accelerate the development cycle and iterate rapidly. However, I operate these tools in a strictly directed, human-in-the-loop capacity—personally architecting, verifying, and refining all code and logic to maintain high technical standards. 

**Designing for Safety & Reliability**
Because I design systems meant to support people during vulnerable or high-stress moments, system safety is paramount. I engineer comprehensive test suites (like the 160 tests written for AuraPod) to ensure that systems behave exactly as intended. If a system encounters an error or ambiguity, it is programmed to fail safely, transparently, and gracefully, never making assumptions that could compromise user trust.

### Toolkit

`Python` `FastAPI` `WebSockets` `JavaScript` `Tailwind` `Gemini API` `pytest` `Figma` `Framer` `Webflow`

**Methodologies:** Zero-shot classification, system prompt design, human-in-the-loop UX, semi-structured interviews, qualitative coding, literature review, design systems.

### Elsewhere

San Francisco, CA · [Portfolio](https://samanthalin.vercel.app/) · [LinkedIn](https://linkedin.com/in/samanthalin13)
