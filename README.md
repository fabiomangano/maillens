# MailLens

**An intelligent email analysis and risk assessment application powered by machine learning, NLP and large language models.**

MailLens combines multiple detection techniques to evaluate email legitimacy, identify suspicious content and generate detailed risk assessment reports.

Originally developed as part of my **Master's thesis in Computer Science at the University of Catania**, the project explores a hybrid approach to email security through modular analysis, configurable scoring and AI-assisted classification.

## Screenshots

### Dashboard

<img src="doc/Screenshot%202026-12-04%20130855.png" width="100%" alt="MailLens Dashboard" />

### Analysis Report

<img src="doc/Screenshot%202026-12-04%20131353.png" width="100%" alt="Multidimensional Analysis Report" />

### Security Risk Assessment

<img src="doc/Screenshot%202026-12-04%20131407.png" width="100%" alt="Security Risk Assessment" />

<details>
  <summary><b>Email Upload and Parsing</b></summary>

  <img src="doc/Screenshot%202026-12-04%20131238.png" width="100%" alt="Email Upload" />

  <img src="doc/Screenshot%202026-12-04%20131329.png" width="100%" alt="Email Parsing" />

</details>

<details>
  <summary><b>Classification Feedback</b></summary>

  <img src="doc/Screenshot%202026-12-04%20131429.png" width="100%" alt="Classification Feedback" />

</details>

<details>
  <summary><b>LLM Provider Configuration</b></summary>

  <img src="doc/Screenshot%202026-12-04%20131845.png" width="100%" alt="LLM Configuration" />

</details>

## Overview

Traditional spam detection systems rely primarily on content-based classification or predefined filtering rules.

MailLens integrates multiple analytical perspectives into a unified detection pipeline:

- **Technical Analysis** — Email structure, authentication indicators and suspicious patterns.
- **Natural Language Processing** — Text classification, semantic indicators and linguistic patterns.
- **Behavioral Analysis** — Sender reputation and communication patterns.
- **Large Language Models** — Contextual email analysis through configurable AI providers.

The results are aggregated through a configurable scoring engine to produce a multidimensional risk assessment.

## Features

- Structured email parsing and metadata extraction.
- Hybrid rule-based and machine learning classification.
- Technical analysis of email authentication indicators.
- Bayesian classification and TF-IDF feature extraction.
- Sentiment, toxicity and language analysis.
- Sender reputation and behavioral profiling.
- Multi-provider LLM integration.
- Configurable scoring weights and classification thresholds.
- Detailed risk assessment reports.
- Interactive web interface and data visualization.

## Architecture

MailLens follows a **modular client-server architecture**, separating the presentation layer from email processing, detection modules and classification services.

```mermaid
flowchart TD
    A[React Frontend] --> B[REST API]
    B --> C[NestJS Backend]
    C --> D[Email Parsing]

    D --> E[Technical Analysis]
    D --> F[NLP Analysis]
    D --> G[Behavioral Analysis]
    D --> H[LLM Analysis]

    E --> I[Scoring Engine]
    F --> I
    G --> I
    H --> I

    I --> J[Risk Assessment]
    J --> K[Analysis Report]
```

## Detection Modules

### Email Parsing

Extracts structured information from email messages for subsequent analysis.

- Email headers and metadata.
- Sender and recipient information.
- Subject and message body.
- MIME structure and attachments.
- HTML and plain-text content.

### Technical Analysis

Evaluates structural and technical characteristics associated with suspicious emails.

- SPF, DKIM and DMARC indicators.
- Email header analysis.
- Sender and domain characteristics.
- URL and attachment inspection.
- Tracking pixel detection.
- Content obfuscation indicators.
- Suspicious message structures.

### Natural Language Processing

Analyzes email content using statistical classification and NLP techniques.

- Text normalization and preprocessing.
- Tokenization, stop-word removal and stemming.
- TF-IDF feature extraction.
- Bayesian classification.
- Sentiment and toxicity analysis.
- Keyword and topic extraction.
- Language detection.

### Behavioral Analysis

Evaluates sender behavior and communication patterns over time.

- Sender reputation.
- Email frequency and sending bursts.
- Content similarity.
- Temporal anomalies.
- Recipient distribution.
- Mass-mailing indicators.

### Large Language Models

Provides contextual email analysis through configurable AI providers.

| Provider | Execution |
|---|---|
| OpenAI | Remote API |
| Anthropic | Remote API |
| Ollama | Local model execution |

The module supports provider configuration, model selection, connectivity verification and response normalization.

### Scoring Engine

Aggregates detection results into a weighted classification score.

The scoring architecture supports configurable weights, thresholds, penalties and legitimacy indicators.

The resulting assessment includes:

- Spam or ham classification.
- Overall risk score.
- Individual module scores.
- Risk level.
- Analysis summary.
- Security recommendations.

## Engineering Decisions

### Hybrid Detection Architecture

Rather than relying on a single classification algorithm, MailLens combines **deterministic rules, statistical models, behavioral indicators and contextual AI analysis**.

This approach allows email legitimacy to be evaluated from different perspectives and reduces dependence on a single detection technique.

### Modular Analysis Pipeline

Detection responsibilities are separated into dedicated modules, providing clear boundaries between email parsing, technical analysis, NLP, behavioral analysis and result aggregation.

This separation supports independent development, maintenance and extension of the detection techniques.

### Configurable Scoring

Classification weights, thresholds and analysis parameters are externalized through JSON-based configuration.

The detection strategy can therefore be adjusted without modifying the underlying classification algorithms.

Individual module scores provide additional visibility into the factors contributing to the final classification.

### Multi-provider AI Integration

The LLM module supports both remote AI providers and locally executed models.

This approach provides flexibility in model selection and deployment, including the possibility of local LLM analysis through Ollama.

### Human-in-the-loop Classification

The application allows users to provide feedback on email classification results by labeling messages as spam or legitimate.

Feedback contributes to the labeled training dataset, supporting subsequent model training and refinement.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Build Tooling | Vite |
| UI Components | Mantine |
| Data Visualization | Recharts |
| Backend | Node.js, NestJS, TypeScript |
| Machine Learning | Bayesian classification |
| Natural Language Processing | Natural, TF-IDF |
| Artificial Intelligence | OpenAI, Anthropic, Ollama |
| Email Processing | MailParser |
| Communication | REST API, Axios |
| Testing | Jest, Supertest |

## Project Structure

```text
maillens/
├── backend/
│   ├── config/
│   ├── data/
│   ├── model/
│   ├── storage/
│   ├── src/
│   │   ├── email-upload/
│   │   ├── feedback/
│   │   ├── model/
│   │   ├── pipeline/
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   ├── behavioral/
│   │   │   ├── config/
│   │   │   ├── llm/
│   │   │   ├── nlp/
│   │   │   ├── parsing/
│   │   │   ├── result/
│   │   │   └── technical/
│   │   └── utils/
│   └── test/
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── contexts/
│       ├── hooks/
│       ├── pages/
│       ├── theme/
│       └── types/
├── doc/
├── test-dataset/
│   ├── ham/
│   └── spam/
└── package.json
```

## Getting Started

### Prerequisites

- Node.js 22+
- npm

### Installation

```bash
git clone https://github.com/fabiomangano/maillens.git
cd maillens

npm ci
npm ci --prefix backend
npm ci --prefix frontend
```

### Start the Application

Run the frontend and backend concurrently:

```bash
npm start
```

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:3000/api |

### Configuration

Backend configuration files are located in `backend/config/`.

Configuration includes:

- Detection module parameters.
- Scoring weights and classification thresholds.
- LLM provider and model settings.

External LLM providers require valid API credentials. Local LLM analysis requires a running Ollama instance and a compatible model.

Do not commit API keys or sensitive configuration values to the repository.

## Testing and Quality

The backend includes a Jest-based testing infrastructure supporting unit testing, end-to-end testing and code coverage.

```bash
cd backend

npm test
npm run test:e2e
npm run test:cov
```

The repository also includes a labeled email dataset for classification testing.

```text
test-dataset/
├── ham/
└── spam/
```

## Production Build

Build the frontend and backend:

```bash
npm run build --prefix frontend
npm run build --prefix backend
```

Start the compiled backend:

```bash
npm run start:prod --prefix backend
```

The compiled frontend can be deployed through a static web server configured to communicate with the backend API.

## Technical Documentation

Detailed technical documentation is available in the `doc/` directory.

| Module | Documentation |
|---|---|
| Architecture | [Architecture Overview](doc/architecture.md) |
| Email Parsing | [Parsing Documentation](doc/Email-Parsing-Documentation.md) |
| Technical Analysis | [Technical Module](doc/Modulo-Tecnico-Documentazione.md) |
| Technical Metrics | [Technical Metrics](doc/technical-metrics.md) |
| NLP | [NLP Module](doc/Modulo-NLP-Documentazione.md) |
| Behavioral Analysis | [Behavioral Module](doc/Modulo-Behavioral-Documentazione.md) |
| LLM | [LLM Module](doc/Modulo-LLM-Documentazione.md) |
| Scoring Engine | [Result Module](doc/Modulo-Result-Documentazione.md) |

## Limitations

Email classification is probabilistic and may produce false positives and false negatives. Results should be interpreted as risk indicators rather than definitive security guarantees.

External LLM analysis may transmit email content to third-party providers. Sensitive messages should be handled according to applicable privacy and security requirements.

## Author

**Fabio Mangano — Frontend Technical Lead & Software Engineer**

Developed as part of a Master's thesis in Computer Science at the University of Catania.

[GitHub](https://github.com/fabiomangano) · [LinkedIn](https://linkedin.com/in/fabiomangano)
