# Study Guide: Azure AI Fundamentals (AI-900)

> **Retired exam:** Microsoft retired AI-900 on June 30, 2026. This repository is historical study material, not preparation for an active exam. See Microsoft's [AI-900 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-900) and the current [AI-901 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901). The AI-901 objectives differ; this repository is not an AI-901 guide.

> A landing zone is a general `cloud framework that sets up the core structure for all workloads`. Workloads build on this foundation with environments and deployment pipelines suited to their own requirements; the same stages or pipelines are not mandatory for every workload.

> **Note**
>
> These questions and answers are unofficial historical practice material. Product capabilities and recommendations may have changed; check the linked Microsoft documentation before applying them.


> `How we move from basic coding all the way to AI agents?`


```mermaid
flowchart LR
    A[Scripting: Line-by-line instructions] --> B[Machine Learning: Packages + statistical foundations]
    B --> C[LLMs: Generate and transform content]
    C --> D[Agents: Models with tools and orchestration]

    %% Styling
    classDef step fill:#4a90e2,stroke:#333,stroke-width:2px,color:#fff,font-weight:bold;
    class A,B,C,D step;

    %% Extra notes
    A:::step
    B:::step
    C:::step
    D:::step
```

<details markdown="1">
<summary><b> More details about it here </b> (Click to expand)</summary>
  
> - We all `start with scripting`, no matter the language, it’s the first step. `Simple/complex instructions, written line by line`, to get something done
> - Then comes `machine learning`. At this stage, we’re not reinventing the math, we’re `leveraging powerful packages built on deep statistical and mathematical foundations.` These tools let us `automate smarter processes, like reviewing claims with predictive analytics. You’re not just coding anymore; you’re building systems that learn and adapt.`
> - `LLMs`. This is what most people mean when they say `AI.` Think of `yourself as the architect, and the LLM as your strategic engine. You can plug into it via an API, a key, or through integrated services. LLMs generate responses and can assist with reasoning tasks, but outputs can be inaccurate and require evaluation.`
> - And finally, `agents`. Agentic applications combine models with instructions, tools, and orchestration. Depending on permissions and design, they can interact with tools or initiate workflows; apply appropriate controls and human oversight.

</details>

## Content

- [Artificial Intelligence: Sample Questions and Answers](https://cloud2br-msftlearninghub.github.io/AI-900StudyGuide/artificial-intelligence/)
- [Machine Learning: Sample Questions and Answers](https://cloud2br-msftlearninghub.github.io/AI-900StudyGuide/machine-learning/)
- [Computer Vision: Sample Questions and Answers](https://cloud2br-msftlearninghub.github.io/AI-900StudyGuide/computer-vision/)

## Skills measured

- Describe Artificial Intelligence workloads and considerations
- Describe fundamental principles of machine learning on Azure
- Describe features of computer vision workloads on Azure
- Describe features of Natural Language Processing (NLP) workloads on Azure
- Describe features of generative AI workloads on Azure

> **Tip**
>
> Check out:
>
> - [Certification poster v2026](https://github.com/Cloud2BR-MSFTLearningHub/AI-900StudyGuide/blob/main/docs/Certification-Poster_en-us-2026.pdf)
> - [Certification poster v2025](https://github.com/Cloud2BR-MSFTLearningHub/AI-900StudyGuide/blob/main/docs/Certification-Poster-en-us-2025.pdf)

<div align="center">
  <img src="https://github.com/user-attachments/assets/1a24a5f6-51d1-497c-8065-e9a8449145d2" alt="Centered Image" style="border: 2px solid #4CAF50; border-radius: 5px; padding: 5px; width: 200px;"/>
</div>

Badge from [Credly](https://www.credly.com/org/microsoft-certification/badge/microsoft-certified-azure-ai-fundamentals)
