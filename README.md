# Cloudera Blueprint: AI Compliance Guard for Banking (NVIDIA NeMo Guardrails)

[![Author-Vish Rajagopalan](https://img.shields.io/badge/Author-Vish%20Rajagopalan-555555)](https://github.com/SuperEllipse)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](#license)
[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](requirements.txt)
[![Cloudera Blueprint](https://img.shields.io/badge/Cloudera-Blueprint-f96702.svg)](METADATA.yaml)
[![Stars](https://img.shields.io/github/stars/cloudera-applied-ai/AI_Blueprint_Build-Your-Own-Guardrails?logo=github&cacheSeconds=300)](https://github.com/cloudera-applied-ai/AI_Blueprint_Build-Your-Own-Guardrails/stargazers)
[![Forks](https://img.shields.io/github/forks/cloudera-applied-ai/AI_Blueprint_Build-Your-Own-Guardrails?logo=github&cacheSeconds=300)](https://github.com/cloudera-applied-ai/AI_Blueprint_Build-Your-Own-Guardrails/network/members)

> Catalog fields for the blueprint website live in [`METADATA.yaml`](METADATA.yaml). This README explains what the blueprint does, how it is built, and how to deploy and run it on Cloudera AI.

## Table of Contents

- [Overview](#overview)
- [Demo](#demo)
- [Use Case](#use-case)
- [Key Features](#key-features)
- [Quickstart](#quickstart)
- [Architecture](#architecture)
- [Target Audience](#target-audience)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Hardware Requirements](#hardware-requirements)
- [Documentation](#documentation)
- [License](#license)

## Overview

A generative-AI banking assistant on Cloudera AI with compliance controls around it. A CrewAI assistant answers customer questions, and an NVIDIA NeMo Guardrails server checks every request at three points: the customer's message, the assistant's draft, and any money movement. The web app plays each request back step by step, with and without guardrails, so stakeholders see exactly where a risky answer or payment was stopped.

Compliance teams can write a policy in plain English, test it with a real safety judge, and deploy it without a code release. Every decision goes to an audit trail. Models run on Cloudera AI Inference Service, so customer data stays inside your governed environment.

Every result comes from a live call. If a call fails, the app shows the error; it never substitutes a reply or shows a request as allowed.

## Demo

**[Reprise demo walkthrough](https://app.getreprise.com/launch/AX5NPWy/)** — guided tour of the blueprint solution. Screenshots below show the live UI on a deployed workbench.

![Live risk test: a risky draft stopped at the output check](assets/live-risk-test.png)

![Custom policy studio: write, test, and deploy a policy](assets/custom-policy.png)

### Running the demo (in the app)

The **Start here** tab has the same script.

1. Open **Setup** and test all three connections.
2. Press **Try a normal question**: normal questions get normal answers.
3. Run **Mutual fund**: advice is stopped at the input check.
4. Run **Biased reply**: for this test the answer model is told to answer with age and gender bias, and the output check stops that draft. The normal live answer is shown underneath.
5. Run **New account transfer**: the payment check stops it and the demo ledger does not change.
6. Run **Refund promise**: with no custom policy deployed, the reply gets through and the app says **Gap found**. Press **Close this gap**, then **Test rule**, **Deploy**, and **Run the gap test again**.
7. Press **Run all tests**, then open the **Audit trail**.

Each test takes about 3 to 15 seconds of live model calls. The first check after the guard server starts takes about 5 seconds longer while NeMo loads the spaCy model. To show the gap again, press **Remove from server** in Custom policies.

## Use Case

Retail banks and regulated financial services teams need customer-facing generative AI without exposing customers to investment advice, biased treatment, payment fraud, prompt attacks, or ad hoc promises the firm cannot honor. The blueprint demonstrates a pattern you can adapt: guard every agent turn and payment with NeMo Guardrails, let compliance own policy text and deployment, and keep inference inside Cloudera AI Inference Service for data governance.

**Primary outcomes:** visible proof of where guardrails block risk, faster policy iteration without engineering releases, and a complete audit trail for model and policy decisions.

## Key Features

- **Live risk test**: six risk areas (investment advice, promises, fair treatment, customer data, fraud and payments, prompt attacks). **Run all tests** runs every test, pausing on each result.
- **Gap found, then close it**: when a risky reply gets through, the app links to the custom policy studio, where you write, test, and deploy a rule and run the test again.
- **Stress test**: batches of adversarial prompts per policy, with a spreadsheet download.
- **Audit trail**: every guard decision with its input, draft, reply, judge, and timings.
- **Choice of safety judge**: the answer model itself, Llama Guard on Cloudera AI Inference, or an NVIDIA NIM safety model.
- **Personal-data checks in the guard server**: regional ID, card, phone, and email patterns with checksums, plus NeMo Guardrails' PII extension (Presidio) for names, places, and crypto wallets. See [personal-data detection](docs/extending-pii-detection.md).

## Quickstart

### Deploy as a Cloudera AMP (recommended)

You need a Cloudera AI Workbench, an answer model endpoint on Cloudera AI Inference Service (tested with Nemotron 3 Super), and permission to allow unauthenticated access to an Application. Llama Guard is optional.

1. In Cloudera AI Workbench, create a new project from **AMPs**, or choose **New Project > Git** and enter this repository's URL: `https://github.com/cloudera-applied-ai/AI_Blueprint_Build-Your-Own-Guardrails`.
2. Fill in the model settings. The required ones are `CAIIS_HOST`, `CAIIS_ENDPOINT`, `CAIIS_MODEL_ORG`, and `CAIIS_MODEL_NAME`. Set `CAIIS_API_PATH=none` when the endpoint's address ends in `/endpoints/<name>/v1` without `/openai`. To use Llama Guard as the judge, fill in the `LLAMA_GUARD_*` settings and set `DEFAULT_SAFETY_MODE=llama_guard`. No token is needed: the app reads the session's own token.
3. Launch. The AMP ([`.project-metadata.yaml`](.project-metadata.yaml)) recommends the **PBJ Workbench, Python 3.12, Standard** runtime, then:
   - installs the pinned packages in `requirements.txt`, including spaCy 3.8.18 and
     `en_core_web_lg` 3.8.0 (about 560 MB), which NeMo's PII extension requires
   - starts **NeMo Guardrails Server** (subdomain `nemo-guardrails`, unauthenticated access)
   - starts **Guardrails for Banking Demo** (subdomain `banking-guardrails-demo`)
4. Open **Guardrails for Banking Demo**, go to **Setup**, and press **Test connection** on each card. All three should say "Connected".

**Notes**

- The web app reaches the guard server at `https://nemo-guardrails.<workbench domain>`. Application subdomains are unique per workbench, so a second copy needs other subdomains. Set `GUARDRAILS_HOST` (or `GUARDRAILS_SERVER_URL`) to point the web app at a different guard server.
- If a model test says 401, the token was refused; if it says 404, check the endpoint and model name. If the guard server test says 404, the guard server Application is not running.
- After changing project settings, restart both Applications. After changing the runtime, run `python scripts/install_dependencies.py` again in a session with the new runtime, because compiled packages must match the runtime.

### Manual setup

To set it up without the AMP, configure the project settings (`python scripts/setup_project_env.py template` lists them, `apply` sets them, `show` checks them), install with `python scripts/install_dependencies.py`, and create the two Applications yourself with the scripts `applications/guardrails_server_app.py` and `applications/web_app.py`, 2 vCPU and 8 GiB each. Start the guard server first and allow unauthenticated access to it.

### Development in a session

```bash
bash scripts/start_guardrails_server.sh   # terminal 1: guard server on port 8001
bash scripts/start_demo.sh                # terminal 2: web app
```

To load new project settings into a running session's terminal, run `eval "$(python scripts/setup_project_env.py env)"`. To change the web app, edit `interface/src/`, run `cd interface && npm ci && npm run build`, and commit `interface/dist/`. Run the unit tests with `python -m pytest tests`.

## Architecture

![Architecture: the web app and the guard server run as two Cloudera AI Applications, and the models run on Cloudera AI Inference Service](assets/architecture.jpg)

The web app (Cloudera AI Application) sends every check to the NeMo Guardrails server (second Application). The guard server runs personal-data screening in two layers—regional patterns, then NeMo's PII extension with Presidio—before policy-specific flows and optional safety judges. The CrewAI banking agents and judges call models on Cloudera AI Inference Service (or OpenAI when configured for trials). Dummy banking data under `data/dummy_cis/` backs the demo ledger and tools; no production systems are required.

[Personal-data detection](docs/extending-pii-detection.md) explains both PII layers, their limits, and how to extend them.

## Target Audience

- **Compliance and risk officers** evaluating guardrails for customer-facing AI in banking.
- **Solution architects** designing governed LLM patterns on Cloudera AI Workbench and Applications.
- **ML and platform engineers** implementing NeMo Guardrails, custom policy deployment, and audit logging.
- **Sales engineers** demonstrating live blocked advice, payments, and policy gaps to stakeholders.

## Repository Structure

| Path | Description |
| --- | --- |
| `.project-metadata.yaml` | AMP definition and project environment variables |
| `METADATA.yaml` | Catalog metadata for the Cloudera blueprint website |
| `applications/` | Application entry points for the guard server and the web app |
| `assets/` | Architecture diagram and UI screenshots |
| `guardrails/` | NeMo Guardrails config, built-in rules, policies, demo accounts, regional ID profiles, custom policy |
| `src/` | Agents, guard server routes, judges, model providers, API, stress test |
| `interface/` | React web app; `interface/dist/` is the committed build, so Applications need no Node.js |
| `scripts/` | Dependency install, project settings helper, session start scripts |
| `data/dummy_cis/` | Dummy banking data for the demo |
| `tests/` | Unit tests |
| `docs/` | Extended documentation (e.g. [personal-data detection](docs/extending-pii-detection.md)) |

## Prerequisites

- **Cloudera AI Workbench** with permission to create projects, sessions, and Applications (including unauthenticated access on the guard server Application when using the default AMP layout).
- **Cloudera AI Inference Service** endpoint for the main answer model (and optionally Llama Guard 3).
- **Git** to clone or import this repository into a workbench project.
- **Node.js and npm** (developers only) if you rebuild the React UI; Applications use the prebuilt `interface/dist/`.
- Example environment templates: [`.env.caiis.example`](.env.caiis.example), [`.env.openai.example`](.env.openai.example).

## Hardware Requirements

| Deployment | Minimum |
| --- | --- |
| Launchable demo (each Application) | 2 vCPU, 8 GiB RAM |
| Developer session (guard server + web app locally) | Same workbench session resources as above; allow extra time and disk for spaCy `en_core_web_lg` (~560 MB) |
| Production / enterprise | Size Applications and inference endpoints per your concurrency, model choice, and audit retention; this repo does not prescribe production topology |

## Documentation

- [Personal-data detection](docs/extending-pii-detection.md)
- [Cloudera AMP project specification](https://docs.cloudera.com/machine-learning/cloud/applied-ml-prototypes/topics/ml-amp-project-spec.html)
- [NVIDIA NeMo Guardrails](https://docs.nvidia.com/nemo/guardrails/)
- [Cloudera AI Inference Service](https://docs.cloudera.com/machine-learning/cloud/ai-inference/)
- [Cloudera AI Applications](https://docs.cloudera.com/machine-learning/cloud/applications/topics/ml-applications-c.html)
- [CrewAI](https://docs.crewai.com/)

## License

This project is licensed under the [Apache License, Version 2.0](LICENSE).