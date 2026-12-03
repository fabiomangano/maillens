# Email Spam Detector

A full-stack email security application that combines machine learning, natural language processing, technical analysis, behavioral profiling and large language models to detect spam and suspicious email content.

The system implements a modular detection architecture with configurable scoring algorithms, multidimensional risk assessment and detailed analysis reports.

## Overview

Traditional spam detection systems rely primarily on content-based classification or predefined filtering rules.

Email Spam Detector combines multiple analytical approaches to evaluate email legitimacy from different perspectives, including message structure, sender reputation, linguistic patterns and behavioral indicators.

The application also integrates Large Language Models as an additional mechanism for contextual email analysis.

## Features

- Email parsing and metadata extraction
- Technical analysis of email headers and authentication indicators
- Bayesian text classification
- Natural Language Processing and TF-IDF feature extraction
- Sentiment, toxicity and language analysis
- Sender reputation and behavioral analysis
- Multi-provider LLM integration
- Configurable weighted scoring algorithms
- Spam and ham classification
- Multidimensional risk assessment
- Detailed analysis reports and security recommendations
- Interactive web interface

## Architecture

The application follows a modular client-server architecture, separating the presentation layer from the email analysis and classification services.

```text
                    React Frontend
                           │
                       REST API
                           │
                    NestJS Backend
                           │
                     Email Parsing
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
      Technical           NLP           Behavioral
       Analysis         Analysis         Analysis
          │                │                │
          └────────────────┼────────────────┘
                           ▼
                   Scoring Engine
                           │
                           ▼
                    Risk Assessment
                           │
                           ▼
                    Analysis Report
```

An additional LLM analysis module provides contextual classification through configurable AI providers.

## Detection Modules

### Email Parsing

Processes email messages and extracts structured information for subsequent analysis.

- Email headers
- Sender and recipient information
- Subject and message body
- MIME structure
- Attachments
- HTML and plain-text content

### Technical Analysis

Evaluates structural and technical characteristics associated with spam and suspicious emails.

- SPF, DKIM and DMARC indicators
- Email header analysis
- Sender and domain characteristics
- URL and attachment inspection
- Tracking pixel detection
- Content obfuscation indicators
- Suspicious message structures

### Natural Language Processing

Analyzes textual content using machine learning and NLP techniques.

- Text normalization and preprocessing
- Tokenization
- Stop-word removal
- Stemming
- TF-IDF feature extraction
- Bayesian classification
- Sentiment analysis
- Keyword and topic extraction
- Language detection
- Toxicity analysis

### Behavioral Analysis

Evaluates sender behavior and communication patterns over time.

- Sender reputation
- Email frequency
- Sending burst detection
- Content similarity
- Temporal anomalies
- Recipient distribution
- Mass-mailing indicators

### Large Language Models

Provides contextual email analysis through configurable LLM providers.

| Provider | Integration |
|---|---|
| OpenAI | Remote API |
| Anthropic | Remote API |
| Ollama | Local model execution |

The module supports provider configuration, model selection, connectivity verification and response normalization.

### Scoring Engine

Aggregates the results of the technical, NLP and behavioral modules into a weighted classification score.

The scoring architecture supports configurable weights, thresholds, penalties and legitimacy indicators.

The resulting assessment includes:

- Spam or ham classification
- Overall risk score
- Individual module scores
- Risk level
- Analysis summary
- Security recommendations

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| UI | Mantine, Recharts |
| Backend | Node.js, NestJS, TypeScript |
| Machine Learning | Bayesian classification |
| Natural Language Processing | Natural, TF-IDF |
| Artificial Intelligence | OpenAI, Anthropic, Ollama |
| Email Processing | MailParser |
| Communication | REST API, Axios |
| Testing | Jest, Supertest |

## Project Structure

```text
spam-detector/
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

Clone the repository:

```bash
git clone https://github.com/fabiomangano/spam-detector.git
cd spam-detector
```

Install the project dependencies:

```bash
npm ci
npm ci --prefix backend
npm ci --prefix frontend
```

### Start the Application

Run the frontend and backend concurrently:

```bash
npm start
```

The application is available at:

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:3000/api |

### Configuration

The backend provides JSON-based configuration files located in:

```text
backend/config/
```

Configuration includes analysis parameters, scoring weights, classification thresholds and LLM provider settings.

External LLM providers require valid API credentials. Local LLM analysis requires a running Ollama instance and a compatible model.

Do not commit API keys or sensitive configuration values to the repository.

## Testing

The backend includes a Jest-based testing infrastructure with support for unit testing, end-to-end testing and code coverage.

```bash
cd backend

npm test
npm run test:e2e
npm run test:cov
```

The repository also includes a labeled email dataset for classification testing:

```text
test-dataset/
├── ham/
└── spam/
```

## Production Build

Build the frontend:

```bash
npm run build --prefix frontend
```

Build the backend:

```bash
npm run build --prefix backend
```

Start the compiled backend:

```bash
npm run start:prod --prefix backend
```

The compiled frontend can be deployed through a static web server configured to communicate with the backend API.

## Documentation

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

Spam detection is probabilistic and may produce false positives and false negatives. Classification results should be treated as risk indicators rather than definitive security guarantees.

External LLM analysis may transmit email content to third-party providers. Sensitive messages should be handled according to applicable privacy and security requirements.

## Author

**Fabio Mangano**

Developed as part of a Master's thesis in Computer Science at the University of Catania.

[GitHub](https://github.com/fabiomangano)
