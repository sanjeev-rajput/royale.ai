# royale.ai — AI-assisted K–12 Learning with Apache Royale

**Explore a topic. Learn from relevant resources. Practise. Understand the feedback. Choose what to do next.**

[![Live application](https://img.shields.io/badge/Live%20Demo-Open%20royale.ai-2563eb?style=for-the-badge)](https://sanjeev-rajput.github.io/royale.ai/)

**royale.ai** is an evolving K–12 learning proof of concept that brings together conversational AI, topic-based learning, curriculum-linked resources, assessment practice, structured question banks and NCERT-grounded explanations. It is built with **Apache Royale** on the frontend and **Node.js / Express** services on the backend.

The goal is not to add a chatbot beside a quiz. The goal is to connect a learner's class, subject and topic with suitable learning resources, meaningful practice, assessment evidence and helpful explanations—while keeping the learner in control of the next step.

> **Project status:** Demonstrable proof of concept (POC). The application has working learner flows, but it is not presented as a production-certified learning platform or as a system that has proven learning gains.

---

## At a glance

- **Learner-centred:** learners choose a class, subject and topic, then decide how to continue.
- **Multiple learning experiences:** AI K–12 conversational learning, Agentic Learning and Adaptive Learning are distinct experiences.
- **More than chat:** catalogue activities, learning videos, AI practice, structured Question Bank assessments and topic explanations work together.
- **NCERT-aware:** separate NCERT Question Bank data and an NCERT document-retrieval path support different learning tasks.
- **Educationally governed:** curriculum data and SME-authored instruction profiles are kept configurable rather than embedded throughout the application logic.
- **Model-flexible:** a central backend provider layer supports Ollama, OpenRouter and Cloudflare Workers AI adapters.
- **Built with Royale:** ActionScript / MXML components compile to browser JavaScript, with Apache Royale Jewel and Spectrum UI components.

## Try the application

**Live application:** <https://sanjeev-rajput.github.io/royale.ai/>

The public `royale.ai` repository is the GitHub Pages publishing repository for the compiled frontend. It contains the published frontend build; it is not the complete development source tree.

---

## The learning experience

A learner starts with a class, subject and topic. The experience then brings together topic-related material and practice. The learner is not forced through a fixed sequence.

The four principal choices are intentionally kept in this order:

1. **Explore More Learning Activities** — discover activities from the configured learning catalogue.
2. **Watch More Learning Videos** — continue with videos related to the selected topic.
3. **Test Your Understanding with AI Practice** — attempt a topic-focused AI assessment and review the results.
4. **Practice with the Question Bank** — use a separate curated-question practice path.

The application can show explanations, answers, marks and question-level feedback. Learners can review, practise again, explore a resource or choose another topic.

### Three related, but distinct, learning experiences

| Experience | What it is for |
|---|---|
| **AI K–12 Learning** | A conversational learning experience for asking questions, exploring topics and learning through a natural-language interaction. |
| **Agentic Learning** | An agent-oriented learning experience that coordinates learning conversations and assessment workflows, including AI assessment and Question Bank practice. |
| **Adaptive Learning** | A topic-focused session that connects catalogue activities, videos, explanations, AI Practice, Question Bank assessment and session-level progress. |

These experiences share backend capabilities where useful, but they are not intended to be collapsed into one undifferentiated chatbot flow.

### Adaptive Learning: learner choice and session progress

The Adaptive Learning flow brings together:

- Class, subject and topic selection.
- Topic explanations.
- Catalogue-linked learning activities.
- Topic-related videos.
- AI Practice assessments.
- Question Bank assessments.
- A session-level **My Learning Progress** view after at least three completed assessments.

An optional **Adaptive Intelligence** setting controls an additional AI teaching response after an assessment. Turning this option off does not turn off the AI capabilities required by the other learning workflows. Assessment completion and recorded results remain available even if the optional teaching request cannot be completed.

Progress is currently session-scoped. It should not be interpreted as a persistent learner profile, long-term mastery record or cross-session analytics.

---

## AI, assessment and educational responsibility

The application deliberately separates assessment authority from AI-generated teaching support.

| Responsibility | Owned by |
|---|---|
| Capturing learner answers and assessment evidence | Application / Node.js backend |
| Answer keys, objective correctness, marks and assessment outcomes | Application / Node.js backend |
| Curriculum expectations, age-appropriate guidance, examples and quality standards | Educators and subject-matter experts (SMEs), expressed through configuration |
| Explanations, teaching examples and interpretation of supplied evidence | Selected LLM, operating under the supplied educational guidance |

An LLM response is not the authority for marks, answer keys or learner records. An incorrect answer is evidence to consider; by itself, it is not proof of a misconception. AI-generated interpretations should be treated as suggestions that require appropriate educational judgement.

### Configurable educational guidance

The repository includes configuration for:

- Learning catalogues and their CSV data.
- Learning-language rules, intent phrases and topic aliases.
- Adaptive Learning recommendation policy.
- SME instruction profiles for different educational contexts.

This allows instructional style, assessment guidance, quality expectations and examples to evolve without scattering subject-specific rules throughout the UI and service code.

---

## Question Bank and NCERT content

The application keeps structured question practice separate from document-grounded explanations.

### Structured Question Bank assessments

The backend uses versioned manifests and topic files to organise question data by class, subject and topic. The assessment service:

1. Loads the selected topic from the configured repository.
2. Filters for valid scored questions.
3. Selects the requested number of questions.
4. Creates a server-managed assessment attempt.
5. Validates the submitted answers.
6. Calculates marks and question-level results on the server.

The repository contains separate data roots for the general Question Bank and the NCERT Question Bank. They use the same assessment contract while keeping their source data separate.

The checked-in v2 manifests currently describe:

- **General Question Bank:** 329 topic entries and 9,697 manifest-declared questions across Classes 6–10.
- **NCERT Question Bank:** 503 topic entries and 26,287 manifest-declared questions across Classes 6–12.

These are manifest figures from the repository snapshot, not a promise that every item is available at runtime. The service validates question structure and publisher-defined marks before offering questions.

### NCERT-grounded explanations using retrieval

Adaptive Learning also has a separate NCERT-grounded explanation path. It retrieves relevant passages from an extracted NCERT learning-material corpus and supplies those passages to the LLM as bounded context.

The current implementation:

- Uses the learner's topic, class, subject and assessment evidence as retrieval context.
- Restricts retrieval by class and subject where that context is available.
- Ranks text passages with a token-based, BM25-style lexical scoring approach.
- Selects a small set of relevant passages (up to five in the explanation flow).
- Retains source metadata and PDF page ranges so the generated explanation can cite the retrieved material.
- Instructs the LLM to use only the supplied passages, cite the provided source references and say when the passages do not contain enough information.

**Important technical distinction:** the current NCERT retrieval implementation is lexical / BM25-style. The inspected implementation does not use an embedding model or vector database for this retrieval path. It is therefore more accurate to describe it as an NCERT-grounded retrieval-augmented explanation flow, not as a vector-search platform.

The committed corpus snapshot reports 393 PDF sources and 8,300 pages, of which 8,280 pages contain extracted text. Its extraction audit also flags 560 pages for review (389 text-corruption flags and 171 empty-page flags). Retrieval filters unusable chunks, but source extraction and educational content quality still require review. RAG output should be treated as a grounded aid—not as a substitute for validating the source material.

The NCERT retrieval path currently normalises learning classes 6–10. The structured NCERT Question Bank has its own manifest coverage, extending through Class 12.

---

## Project architecture

The application follows a browser-client / API-server architecture. Apache Royale owns the learner-facing experience; Node.js owns application workflows, assessment integrity, session orchestration and integrations.

```mermaid
flowchart TB
    Learner["Learner in browser"]
    Royale["Apache Royale UI<br/>ActionScript / MXML<br/>compiled to JavaScript"]
    API["Node.js / Express API"]
    WS["Shared WebSocket services"]

    subgraph Learning["Learning and assessment services"]
        Chat["Conversational learning"]
        Agent["Agentic Learning"]
        Adaptive["Adaptive Learning sessions"]
        Assess["AI assessment<br/>generation and validation"]
        QB["Question Bank<br/>attempts and scoring"]
        RAG["NCERT retrieval<br/>and grounded explanation"]
        Resources["Catalogue activities<br/>and learning videos"]
    end

    subgraph ConfigData["Educational configuration and content"]
        Catalogues["CSV catalogues and manifests"]
        Profiles["SME instruction profiles"]
        Policy["Language rules and<br/>Adaptive Learning policy"]
        QBData["General and NCERT<br/>Question Bank repositories"]
        RAGData["NCERT extracted pages<br/>and text chunks"]
    end

    subgraph AI["Central LLM provider layer"]
        Config["LLM configuration"]
        Registry["Provider registry<br/>and common request lifecycle"]
        Ollama["Ollama"]
        OpenRouter["OpenRouter"]
        Cloudflare["Cloudflare Workers AI"]
    end

    Learner --> Royale
    Royale --> API
    Royale <--> WS
    API --> Chat
    API --> Agent
    API --> Adaptive
    API --> Assess
    API --> QB
    API --> RAG
    API --> Resources
    Chat --> Config
    Agent --> Config
    Adaptive --> Config
    Assess --> Config
    RAG --> Config
    Resources --> Catalogues
    Agent --> Profiles
    Adaptive --> Policy
    QB --> QBData
    RAG --> RAGData
    Config --> Registry
    Registry --> Ollama
    Registry --> OpenRouter
    Registry --> Cloudflare
```

### Frontend — Apache Royale

The frontend is built with Apache Royale, using ActionScript and MXML to create component-driven browser experiences. The Royale compiler targets JavaScript (`JSRoyale`). The UI uses Apache Royale Jewel and Spectrum components alongside project-specific MXML views and ActionScript controllers.

The source tree is organised around application views, reusable components, controllers, models, utilities and configuration. The Adaptive Learning UI has been separated into focused responsibilities, including:

- `AdaptiveLearningMain.mxml`
- `AdaptiveLearningMainController.as`
- `AdaptiveLearningContext.as`
- `AdaptiveSessionController.as`
- `AdaptiveActionController.as`
- `AdaptiveQuestionBankController.as`
- `AdaptiveAssessmentController.as`
- `AdaptiveLearningProgressRenderer.as`
- `AdaptiveLearningPresentationController.as`

### Backend — Node.js and Express

The backend is an ES-module Node.js application built with Express. Its route groups expose capabilities for chat, learning, agent workflows, assessment, Question Bank, Adaptive Learning, authentication, multilingual support and other demo integrations.

The backend is responsible for:

- Validating API input and coordinating learning workflows.
- Managing active learning sessions and assessment attempts.
- Keeping answer keys and assessment scoring on the server.
- Loading curriculum, language and SME configuration.
- Retrieving learning catalogue resources and videos.
- Calling the selected LLM through a shared provider layer.
- Coordinating WebSocket-based features.

### Provider-independent LLM integration

LLM configuration and request orchestration are centralised rather than embedded in individual learning features. The provider registry in the current source includes adapters for:

- **Ollama** — local model hosting.
- **OpenRouter** — hosted model gateway and model selection.
- **Cloudflare Workers AI** — hosted inference.

Provider-specific transport and response handling live behind provider adapters. Common request orchestration handles request lifecycle concerns such as timeouts, cancellation and request status. Provider credentials belong on the server and must not be placed in public frontend files.

### Data and configuration layers

| Data / configuration | Purpose |
|---|---|
| `src/config/learning-catalogs.json` and CSV files | Learning activity catalogues organised around grade, topic, subtopic and activity metadata. |
| `src/config/learning-language.json` | Conversation intent phrases, language behaviour, messages and topic aliases. |
| `src/config/profiles/*.json` | SME-authored instructional and practice guidance. |
| `src/config/adaptive-learning-policy.json` | Adaptive Learning recommendation labels and performance threshold. |
| `node-server/question-bank-data/` | Versioned structured Question Bank data, including a separate NCERT repository. |
| `node-server/rag-bank-data/ncert/` | Extracted NCERT page/chunk corpus and extraction-review artefacts used by the NCERT retrieval path. |

### Runtime and deployment shape

The public frontend is published through GitHub Pages. The Node.js API is hosted separately (the current live backend deployment uses Render). The browser frontend communicates with backend APIs and WebSocket services; the frontend and backend can therefore be built and deployed independently.

The Pages repository is a compiled frontend distribution. The complete development source and backend implementation are maintained separately.

---

## Other Apache Royale demonstrations

The project also retains smaller engineering demonstrations that show Apache Royale components and browser integrations beyond the K–12 learning workflows:

- Drawing canvas and reusable drawing shapes.
- Keyboard- and mouse-controlled mini-games.
- Shopping-cart components and checkout flow experiments.
- Component-driven lists, tables, charts and pagination.
- React and Royale interoperability experiments.
- Google authentication UI integration.
- WebSocket collaboration and message/video components.
- Wikipedia updates, video streaming and stock-data streaming experiments.
- Local-storage and multilingual tutor demonstrations.

These are demonstrations and experiments; they should not be interpreted as separate production services.

---

## Current scope and limitations

royale.ai is a working and evolving POC. Its current boundaries are important:

- Learning sessions, assessment history and progress are session-scoped/in-memory; persistent learner profiles and longitudinal analytics are not part of the current learning design.
- The progress view is a session summary, not a validated mastery score.
- Cross-session diagnosis and automated intervention lifecycles require additional educational design, persistence, governance and validation.
- AI teaching responses depend on the chosen model and the quality of the supplied SME guidance and retrieved source material.
- NCERT RAG depends on a correctly configured retrieval index and on the quality of extracted source text.
- Production adoption would require adopter-specific identity integration, privacy and consent decisions, data retention, security review, monitoring, operational support and service-level planning.
- The application is not represented as enterprise-certified or as having scientifically validated learning outcomes.

The intent is to provide an extensible foundation that can be evaluated with learners, educators, curriculum owners and technology partners before committing to a production-scale implementation.

---

## Technology summary

| Layer | Technology |
|---|---|
| Frontend | Apache Royale, ActionScript, MXML |
| UI components | Apache Royale Jewel, Spectrum |
| Browser output | JavaScript compiled with the Royale compiler (`JSRoyale`) |
| Backend | Node.js, Express |
| Real-time capabilities | WebSocket (`ws`) |
| AI inference | Ollama, OpenRouter, Cloudflare Workers AI adapters |
| Learning content | CSV catalogues, JSON configuration and SME profiles |
| Question Bank | Versioned JSON topic repositories and manifests |
| NCERT retrieval | Extracted PDF page text, JSONL chunks, lexical retrieval and source-page citations |
| Hosting | GitHub Pages frontend, separately hosted Node.js API (Render in the current deployment) |

---

## Project principles

1. **Learner agency:** recommendations can help learners decide what to do next; they do not force a fixed sequence.
2. **Educational governance:** educators and SMEs define educational intent, grade suitability and quality expectations.
3. **Assessment integrity:** the application owns answer keys, marks, correctness and recorded outcomes.
4. **Responsible AI:** LLM output supports explanations and interpretation; it is not an authoritative assessment or learner record.
5. **Evidence before conclusions:** a single incorrect answer is not sufficient proof of a misconception.
6. **Configuration over hardcoding:** curriculum, language and instructional guidance should remain configurable.
7. **Model flexibility:** learning workflows should not depend on one LLM vendor or model.

---

## About Apache Royale

[Apache Royale](https://royale.apache.org/) is an open-source framework for building applications with ActionScript and MXML that compile to JavaScript. This project uses Royale to keep a structured, component-oriented frontend while integrating with modern browser APIs and a separate Node.js backend.

The project explores Royale in two ways: as the foundation for an AI-assisted learning application and as a platform for reusable UI components, interactive demos and service integrations.

---

## Author

**Sanjeev Rajput**

- [LinkedIn](https://www.linkedin.com/in/sanjeev-rajput)
- [Apache Royale](https://royale.apache.org/)

---

*royale.ai is an evolving proof of concept. Features, content coverage, model availability and deployment configuration may change as the application develops.*
