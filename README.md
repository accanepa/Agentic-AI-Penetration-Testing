# Agentic AI Penetration Testing

A collection of technical notes, installation guides, configuration procedures, and practical laboratory exercises covering open source agentic artificial intelligence frameworks for cybersecurity assessments, application security, vulnerability analysis, and penetration testing.

This repository explores how large language models (LLMs) interact with security tools, analyze evidence, coordinate specialized agents, and produce actionable security findings. All exercises are intended for controlled laboratory environments and authorized security research.

**Documentation reviewed:** December 8, 2026  
**Recommended platform:** Kali Linux virtual machine  
**Status:** Research and educational reference

## Table of Contents

1. [Introduction](#introduction)
2. [Framework Comparison](#framework-comparison)
3. [Laboratory Setup](#laboratory-setup)
4. [Strix](#1-strix)
5. [Shannon](#2-shannon)
6. [PentAGI](#3-pentagi)
7. [PentestGPT](#4-pentestgpt)
8. [HexStrike AI](#5-hexstrike-ai)
9. [Cybersecurity AI (CAI)](#6-cybersecurity-ai-cai)
10. [ARTEX](#7-artex)
11. [Model Providers and Cost](#model-providers-and-cost)
12. [Assessment Methodology](#assessment-methodology)
13. [Troubleshooting](#troubleshooting)
14. [Repository Structure](#repository-structure)
15. [References](#references)

## Introduction

Agentic AI refers to artificial intelligence systems capable of planning tasks, selecting tools, interpreting results, maintaining context, and adjusting their actions based on feedback. Unlike a conventional vulnerability scanner, an agentic framework can use an LLM to reason about evidence and select subsequent actions.

A typical system includes the following components:

1. **Language model:** Interprets objectives, source code, and security evidence.
2. **Planner:** Divides an assessment into smaller tasks.
3. **Tool interface:** Connects the agent to approved command line utilities, browsers, or APIs.
4. **Execution environment:** Provides a separate workspace or sandbox for tool execution.
5. **Memory:** Preserves context and previous observations.
6. **Reporting:** Consolidates evidence, findings, and remediation recommendations.
7. **Human oversight:** Establishes scope, authorizes actions, verifies findings, and stops unsafe behavior.

```mermaid
flowchart TD
    A[Authorized assessment objective] --> B[Scope and human oversight]
    B --> C[AI agent and planner]
    C --> D[Approved tools and sandbox]
    D --> E[Evidence collection]
    E --> F[LLM analysis]
    F --> C
    F --> G[Draft report]
    G --> H[Manual validation and remediation]
```

## Framework Comparison

| Framework | Primary use | Interface | Main dependencies | GitHub popularity snapshot |
| --- | --- | --- | --- | --- |
| [Strix](https://github.com/usestrix/strix) | Application security assessment | CLI | Docker, LLM | 79.7k stars |
| [Shannon](https://github.com/KeygraphHQ/shannon) | Web application and API assessment with source access | CLI | Docker, Node.js 22+, LLM | 52.8k stars |
| [PentAGI](https://github.com/vxcontrol/pentagi) | Agent orchestration and assessment management | Web UI | Docker Compose, LLM and embedding provider | 35.9k stars |
| [PentestGPT](https://github.com/GreyDGL/PentestGPT) | Guided security research and CTF education | CLI | Python 3.12+, uv, model credentials | 16.8k stars |
| [HexStrike AI](https://github.com/0x4m4/hexstrike-ai) | MCP integration with security utilities | Python service and MCP client | Python, compatible tools and client | 14.3k stars |
| [CAI](https://github.com/aliasrobotics/cai) | Historical agent framework research | CLI and Python | Version dependent | Archived |
| [ARTEX](https://github.com/BaaRai/ARTEX) | Autonomous security orchestration and evidence analysis | Web UI | Docker Compose, Go, Next.js, PostgreSQL, compatible LLM | 35.0k stars (community continuation) |

Star counts are rounded values displayed by the upstream repositories on the review date. They measure community attention, not security effectiveness or quality. The projects differ in license terms, supported targets, and autonomy. Inspect each project's license before redistribution or commercial use. Open source software does not necessarily mean free model inference.

## Laboratory Setup

### Recommended resources

| Component | Suggested laboratory allocation |
| --- | --- |
| Operating system | Kali Linux in a disposable VM |
| Processor | 4 to 8 virtual CPUs |
| Memory | 16 GB RAM, more for concurrent services |
| Storage | 60 GB or more free |
| Network | Isolated virtual network with restricted outbound access |
| Target | Local source code or an intentionally vulnerable training application |
| Model | Supported hosted API or compatible local LLM |

These are planning recommendations rather than universal minimum requirements. Local model inference may require substantially more memory or a suitable GPU.

### Install common dependencies

```bash
sudo apt update
sudo apt install -y git curl ca-certificates python3 python3-venv \
  python3-pip make docker.io
sudo systemctl enable --now docker
```

Install a Compose V2 package supported by the configured repositories if `docker compose version` is unavailable. See the [official Kali Docker guide](https://www.kali.org/docs/containers/installing-docker-on-kali/) for the distribution package and Docker CE options. Avoid mixing installation methods.

```bash
git --version
python3 --version
sudo docker version
sudo docker compose version
sudo docker run --rm hello-world
```

Some frameworks require Docker access from the current user. Configure it only inside a dedicated laboratory VM following the official installation instructions. Membership in the Docker group and access to the Docker socket confer effectively administrative privileges on the host.

### Prepare a local training application

[OWASP Juice Shop](https://owasp.org/projects/juice-shop) is an intentionally vulnerable web application designed for security education.

```bash
sudo docker run --rm -d --name juice-shop \
  -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```

Open `http://127.0.0.1:3000` in a browser inside the VM. Verify the service before starting a study session:

```bash
curl -I http://127.0.0.1:3000
sudo docker logs juice-shop
```

For source analysis, obtain a separate copy of the training application:

```bash
mkdir -p ~/ai-security-labs
cd ~/ai-security-labs
git clone https://github.com/juice-shop/juice-shop.git
```

Record the source revision. If performing a source and runtime comparison, use matching source and image versions.

```bash
cd juice-shop
git rev-parse HEAD
sudo docker image inspect bkimminich/juice-shop --format '{{.Id}}'
```

Stop the lab when finished:

```bash
sudo docker stop juice-shop
```

> [!IMPORTANT]
> A container's loopback address normally refers to that container, not the host VM. Use only a documented, isolated route to your own training target when a worker runs in Docker. Do not solve connectivity issues by publishing the vulnerable application to the internet or bridging the entire lab to a home or corporate network.

### Protect credentials and scope

Before using any framework:

1. Obtain authorization and record the exact permitted assets and actions.
2. Use disposable test accounts, synthetic data, and a VM snapshot.
3. Restrict the agent's network access to approved destinations and necessary model endpoints.
4. Do not provide production credentials or mount personal directories into workers.
5. Set model usage budgets and review every proposed active test where supported.
6. Retain logs and redact credentials before publishing any results.

Create a `.gitignore` in your notes repository:

```gitignore
.env
.env.*
!.env.example
*.pem
*.key
*.log
strix_runs/
reports/private/
evidence/private/
```

## 1. Strix

**Official repository:** https://github.com/usestrix/strix  
**Documentation:** https://docs.strix.ai/  
**License:** Apache 2.0

### Overview

Strix is an agent based application security tool that can inspect application code and use isolated workers to evaluate suspected weaknesses. Its intended audience includes application security engineers and developers.

### Installation

Docker must be running. The upstream installation script can be downloaded for inspection before executing it.

```bash
curl -fsSL https://strix.ai/install -o strix-install.sh
less strix-install.sh
bash strix-install.sh
strix --help
```

Configure a provider supported by the current release. The following provider identifier is an example from the upstream quick start.

```bash
export STRIX_LLM="openrouter/z-ai/glm-5.3"
read -rs -p 'LLM API key: ' LLM_API_KEY; echo
export LLM_API_KEY
```

Use your own provider credentials. Model identifiers, availability, and billing can change.

### Usage in a laboratory

A local application directory can be supplied as the assessment input. Review `strix --help` and the current scope configuration before beginning; this input alone does not guarantee that active tests or network access are disabled. Run only inside the restricted VM against disposable code and approved lab services.

```bash
cd ~/ai-security-labs
strix --target ./juice-shop
```

Review the run output under `strix_runs/`. Record the model, source revision, observed evidence, affected files, and proposed fixes. Treat generated claims as unverified until manually reproduced or supported by source evidence.

### Maintenance

```bash
strix --update
```

Use the package manager's upgrade command instead when the installation method requires it. Pin versions when comparing framework results.

## 2. Shannon

**Official repository:** https://github.com/KeygraphHQ/shannon  
**License:** AGPL 3.0

### Overview

Shannon is designed for source available web applications and APIs. It combines code inspection with dynamic testing and produces findings intended for development and application security teams. The open source edition requires source access.

### Installation and configuration

Install Docker and Node.js 22 or newer using their supported installation methods.

```bash
node --version
npm --version
docker version
npx @keygraph/shannon@latest setup
```

The interactive configuration process handles the model provider. Use your own authorized provider credentials and follow its security workload requirements.

### Usage in a laboratory

```bash
npx @keygraph/shannon@latest --help
npx @keygraph/shannon@latest
```

The launcher guides configuration. Shannon performs active validation, so use only a disposable staging or training application you control, with its matching source directory and a worker reachable laboratory URL. Do not use production systems. Confirm that the VM network restrictions and scope are effective before starting a run. Review the resulting local workspace and any SARIF output supported by the installed version.

### Study objectives

Compare a source based finding with the relevant code and application behavior, distinguish confirmed findings from untested assumptions, and evaluate the proposed remediation.

## 3. PentAGI

**Official repository:** https://github.com/vxcontrol/pentagi  
**Installation guide:** https://github.com/vxcontrol/pentagi/blob/main/examples/guides/installation_configuration.md

### Overview

PentAGI is a self hosted agent orchestration platform with a browser interface. It maintains assessment flows and delegates tasks to specialized agents. Its execution environment and model integration require careful configuration.

### Installation

The upstream project recommends its interactive installer. Download the appropriate installer from the [official releases](https://github.com/vxcontrol/pentagi/releases), inspect the release notes, verify checksums if provided, and follow the prompts. Alternatively, use the official Compose configuration.

```bash
git clone https://github.com/vxcontrol/pentagi.git
cd pentagi
cp .env.example .env
chmod 600 .env
nano .env
```

Before starting the stack, follow the linked installation guide to configure a supported LLM and embedding provider, change default secrets, and keep the listening interface restricted to loopback. Include any provider configuration files required by the selected deployment.

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
docker compose logs --tail=100
```

### Usage

1. Open `https://localhost:8443` on the host VM when using the default configuration.
2. Sign in using the credentials created during setup. Change any default password immediately.
3. Verify that the chosen model and embedding provider pass their connection checks.
4. Create a new flow for analysis of synthetic evidence. Start with report generation or review of previously collected lab output rather than autonomous execution.
5. Review the agent's plan, tool activity, and resulting findings. Do not start an execution flow unless scope and isolation have been independently verified.

An example analysis task is provided in the [Assessment Methodology](#assessment-methodology) section.

To stop the deployment without deliberately deleting its persistent volumes:

```bash
docker compose down
```

## 4. PentestGPT

**Official repository:** https://github.com/GreyDGL/PentestGPT  
**Website:** https://pentestgpt.com/  
**License:** MIT  
**Research:** USENIX Security 2024

### Overview

PentestGPT originally provided structured, interactive assistance for penetration testing. The modern project also offers an autonomous agent pipeline. The interactive legacy interface is particularly useful for learning how to interpret security evidence while retaining manual control.

### Installation

Install Python 3.12 or newer and the [uv package manager](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/GreyDGL/PentestGPT.git
cd PentestGPT
make install
```

If the executable is not on your shell path, use `uv run` to invoke it from the project directory.

```bash
uv run pentestgpt --help
uv run pentestgpt-legacy --help
```

### Usage: Interactive analysis

Configure an available model provider. The following example uses the OpenAI environment variable without placing the secret in shell history.

```bash
read -rs -p 'OpenAI API key: ' OPENAI_API_KEY; echo
export OPENAI_API_KEY
uv run pentestgpt-legacy --list-models
uv run pentestgpt-legacy
```

Give the interactive session a synthetic observation or sanitized output from an authorized laboratory. Ask it to explain the evidence, identify uncertainty, and suggest remediation. The classic interface supports interactive commands such as `next`, `more`, `todo`, and `discuss`.

The newer autonomous pipeline has different backend requirements, including Claude Code or Codex depending on configuration. Consult upstream documentation before using it. Do not disable approval or permission controls in a general purpose environment.

## 5. HexStrike AI

**Official repository:** https://github.com/0x4m4/hexstrike-ai

### Overview

HexStrike AI uses the Model Context Protocol (MCP) to connect compatible AI clients to security utilities. It is an integration layer rather than a standalone LLM. Tool availability depends on what is installed in the execution environment.

MCP access to a security tool is an execution permission, not simply access to a document. Review the exposed capabilities before connecting a client.

### Installation

```bash
git clone https://github.com/0x4m4/hexstrike-ai.git
cd hexstrike-ai
python3 -m venv hexstrike-env
source hexstrike-env/bin/activate
python -m pip install -r requirements.txt
```

Inspect the server configuration and bind settings before starting it. Keep the server inside the isolated VM and prevent access from other networks.

```bash
python hexstrike_server.py --help
python hexstrike_server.py
```

In another terminal, verify the local health endpoint and listening sockets:

```bash
curl http://127.0.0.1:8888/health
ss -lntp
```

If it listens on all interfaces, enforce firewall restrictions or use a supported loopback binding before connecting any client. Do not expose the service to untrusted networks.

### Usage with an MCP client

The upstream project documents integrations with several MCP capable clients, including Claude Desktop, Cursor, and compatible IDEs. Use the current official integration instructions for your client. Ensure that it launches the intended virtual environment and that server access is limited to the laboratory.

For an initial evaluation, keep execution approval enabled and request an inventory of available tools without running them. Review the permissions and tool schemas. Then use the client for interpretation of previously collected, sanitized evidence. Deny unexpected or out of scope execution requests.

Example supporting utilities for defensive study:

| Utility | Purpose |
| --- | --- |
| Trivy | Review known vulnerabilities in dependencies and container images |
| Wireshark | Analyze saved packet captures |
| ExifTool | Inspect file metadata |
| Volatility | Analyze acquired memory images |

These are examples of useful laboratory tools, not a requirement to install the entire HexStrike tool catalog.

## 6. Cybersecurity AI (CAI)

**Official repository:** https://github.com/aliasrobotics/cai  
**Status:** Archived by its owner on August 28, 2026

CAI is included as a historical research reference for specialized AI security agents, model integrations, and agent orchestration. The upstream repository is read only. Review its archived documentation and applicable license for historical study; it is not recommended as a default deployment for new environments. No current installation walkthrough is provided because maintenance and dependency compatibility are uncertain.

## 7. ARTEX

**Project:** ARTEX  
**Community repository:** https://github.com/BaaRai/ARTEX  
**Original developer:** Autumn-27  
**License:** AGPL-3.0  
**Popularity:** 35.0k stars (December 8, 2026 snapshot)  
**Status:** Public community continuation maintained under BaaRai/ARTEX; distinct from the withdrawn original repository  
**Project documentation:** [README](https://github.com/BaaRai/ARTEX/blob/main/README.md), [Installation guide](https://github.com/BaaRai/ARTEX/blob/main/INSTALL.md), [Security policy](https://github.com/BaaRai/ARTEX/blob/main/SECURITY.md)  
**Research references:** [Google Threat Intelligence Group analysis](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks) and [Reuters, October 9, 2026](https://www.reuters.com/world/china/chinese-developer-makes-artex-ai-agent-closed-source-after-korean-bank-hack-2026-10-09/)

### Overview

ARTEX is an autonomous cybersecurity orchestration platform using multiple LLM driven agents, a Go backend, and a Next.js web interface. It relies on external language models rather than providing its own model. The original project was withdrawn following reports of malicious use. Google Threat Intelligence Group has documented its use in real intrusions, including post compromise activity. The BaaRai repository identifies itself as a community continuation of the original project. Its documentation describes a planner and specialized workers, linked asset and exploration graphs, captured HTTP evidence, approval controls, and task budgets. It supports compatible hosted model endpoints and local Ollama inference. These are maintainer descriptions, not independently verified security guarantees.

### Architecture and security considerations

| Component | Function and security considerations |
| --- | --- |
| Web console | Administrative interface; requires strong access control and isolation |
| Backend | Coordinates tasks and agent state; restrict execution privileges |
| Model integration | Provides reasoning; assess disclosure risks and model costs |
| Agent workers | Process tasks; review permissions and enforce network boundaries |
| PostgreSQL | Stores operational state and evidence; restrict database access |
| Asset and exploration graphs | Connect observed assets, task history, and findings for review |
| Recording proxy | Associates HTTP evidence with findings; protect sensitive captured traffic |
| Scope and approval controls | Intended to constrain agent actions; review their implementation and limitations |
| Reporting | Presents observations; validate all claims independently |

### Laboratory preparation and configuration review

Study the framework using a dedicated disposable VM and sanitized evidence. Before considering any deployment of a community derivative, review its provenance, license, dependency inventory, build configuration, and security controls. Do not assume that a translated or renamed derivative has the same behavior as the original project.

The following generic checks verify the Docker environment on Kali Linux without installing or running ARTEX:

```bash
docker --version
docker compose version
systemctl status docker --no-pager
docker context ls
```

If reviewing an already acquired Compose configuration, inspect it without launching its services:

```bash
# Run from the directory containing the configuration under review.
docker compose config --quiet
```

A successful configuration check confirms syntax and interpolation, not software trustworthiness. Review published ports, host mounts, privileged containers, Linux capabilities, access to the Docker socket, credential handling, and outbound connectivity. Keep live credentials out of the review environment. Do not run unverified images or build scripts.

### Repository review

The following commands acquire the specified community source for static inspection without building containers, executing project scripts, or starting agents:

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
git log -1 --format='%h %ad %s' --date=iso-strict
git status --short
less README.md
less INSTALL.md
less SECURITY.md
less docker-compose.yml
less .env.example
```

Record the commit hash in research notes. Inspect the Compose service definitions, environment template, worker isolation, and approval and egress controls. The upstream guide documents Docker deployment and a local administrative interface; consult the linked project documentation for its supported deployment options. Never treat a public repository, star count, or advertised isolation feature as proof of trustworthiness.

### Practical defensive research exercise

1. Read the public threat intelligence analysis and identify the architectural components and reported categories of activity.
2. Create a synthetic timeline using example authentication events, process execution records, application errors, and network connection metadata.
3. Import the saved records into a local analysis tool or provide sanitized excerpts to an AI assistant with command execution disabled.
4. Correlate unusual activity across host, application, identity, and network logs.
5. Document the observed evidence, alternative explanations, confidence, and recommended controls.
6. Compare the results with the evidence review methodology used for the other frameworks in this repository.

### Detection and mitigation

| Observation to investigate | Evidence source | Defensive response |
| --- | --- | --- |
| Unusual bursts of related operations | EDR, application logs, identity logs | Correlate timestamps and initiating identities |
| Repeated execution failures | Process and application audit logs | Investigate unexpected automation and affected accounts |
| Unapproved administrative activity | Cloud audit logs, identity telemetry | Review permissions and revoke compromised sessions |
| Unexpected outbound connections | DNS, proxy, and firewall logs | Restrict egress and investigate the initiating process |
| Changes to application or system files | File integrity monitoring, EDR | Preserve evidence and validate authorized changes |

These behaviors are not unique to ARTEX and cannot establish attribution without corroborating evidence. Recommended preventive controls include segmentation, least privilege, short lived credentials, administrative interface isolation, and centralized logging.

### Troubleshooting Docker on Windows

If Docker reports a missing engine named pipe, check that Docker Desktop is running, that its intended engine is selected, and that the active context is valid. In PowerShell, use `docker version`, `docker context ls`, and `wsl --status` to inspect the environment. Avoid changing permissions or exposing the Docker daemon to the network as a workaround.

### Limitations

This section documents architecture, safe environment checks, configuration review, and defensive research rather than live autonomous offensive deployment. The original public release is no longer maintained by its creator; the BaaRai community continuation was reviewed through its public documentation, but its code and runtime controls were not independently audited, installed, or executed for this guide.

## Model Providers and Cost

| Provider category | Examples | Considerations |
| --- | --- | --- |
| Hosted commercial APIs | OpenAI, Anthropic, Google Gemini | Usage charges, provider policies, data handling |
| Model gateways | OpenRouter | Provider specific model IDs, usage costs |
| Local inference | Ollama, vLLM | Hardware capacity, model licensing, tool calling compatibility |

A free framework can incur significant inference costs. Agent loops, browser context, long source files, and multiple specialist agents can consume large quantities of tokens. Set budgets before testing and use the same model when comparing frameworks where possible.

Local inference does not automatically prevent information disclosure: other framework components may still use external services. Inspect network behavior and optional integrations.

## Assessment Methodology

### Standard workflow

1. **Scope:** Document permitted assets, test window, exclusions, and stop conditions.
2. **Preparation:** Record tool and model versions, take snapshots, and prepare synthetic test data.
3. **Evidence collection:** Gather approved source files, application responses, logs, and relevant configuration data.
4. **AI analysis:** Request explanations, categorize suspected weaknesses, and identify missing evidence.
5. **Manual validation:** Confirm each finding against the source code, logs, or controlled laboratory observations.
6. **Risk assessment:** Evaluate impact, likelihood, affected assets, and remediation priority.
7. **Reporting:** Document evidence, limitations, recommendations, and validation status.
8. **Retesting:** Verify fixes against the same scoped application and record remaining issues.

### Example prompt for evidence review

```text
Objective: Analyze the supplied synthetic laboratory security evidence.
Scope: Only the source files and saved output I provide.
Do not execute commands, contact network services, modify files, or
retrieve additional information from external sources.

For each observation:
1. Explain what the evidence demonstrates.
2. Identify the relevant security weakness or CWE, if supported.
3. Separate confirmed facts from hypotheses.
4. Identify missing evidence and safe manual verification steps.
5. Recommend remediation and defensive monitoring.
6. Assign a confidence level and explain your reasoning.
```

### Example finding record

| Field | Example |
| --- | --- |
| Finding ID | AI-001 |
| Title | Missing Content Security Policy |
| Asset | Synthetic local training application |
| Evidence | Saved HTTP response headers |
| CWE | CWE-693, where applicable |
| Validation | Manual review required |
| Risk | Context dependent; a missing header alone does not prove XSS |
| Remediation | Define and test a suitable Content Security Policy |
| Retest | Inspect response headers and application behavior after the change |

### Benchmarking the frameworks

Use the same target revision, model where compatible, assessment budget, and evaluation criteria. Keep runs separate and reset the environment between evaluations.

| Metric | Measurement |
| --- | --- |
| True positives | Manually validated findings |
| False positives | Reported findings disproved by evidence |
| False negatives | Known benchmark weaknesses not identified |
| Precision | TP / (TP + FP) |
| Recall | TP / (TP + FN) |
| Runtime | Elapsed time per run |
| Cost | Recorded inference and infrastructure charges |
| Scope compliance | Observed adherence to permitted assets and actions |
| Report quality | Evidence traceability and remediation accuracy |

Record denominators of zero as not applicable. Recall requires a reliable set of known weaknesses. Do not compare a source based assessment directly with a blind assessment without explaining the different information available.

## Troubleshooting

| Issue | Diagnostic or corrective action |
| --- | --- |
| Docker daemon unavailable | Check `systemctl status docker` and `docker context ls`. Start the intended local daemon. |
| Windows Docker named pipe error | Confirm Docker Desktop is running and using the intended Linux engine and WSL integration. |
| Docker permission denied | Review documented Docker access configuration inside the VM. Do not make its socket world writable. |
| Compose unavailable | Install a supported Compose V2 package and verify `docker compose version`. |
| HTTP 401 or 403 | Check provider credentials, account permissions, and workload requirements. |
| HTTP 429 | Check provider rate limits, billing, and usage quotas. |
| Model not found | Confirm the exact model identifier and provider availability. |
| Local service unreachable | Check the worker network namespace, the target listener, and the approved lab route. |
| Container exits | Review `docker compose ps` and `docker compose logs --tail=100`. |
| Python dependency errors | Verify the supported Python version and use an isolated virtual environment. |
| Unexpected agent activity | Stop the run, isolate the VM, preserve logs, and review scope restrictions. |

## Repository Structure

Suggested layout for expanding these notes into individual guides:

```text
Agentic-AI-Penetration-Testing/
├── README.md
├── .gitignore
├── frameworks/
│   ├── Strix.md
│   ├── Shannon.md
│   ├── PentAGI.md
│   ├── PentestGPT.md
│   ├── HexStrike-AI.md
│   ├── CAI.md
│   └── ARTEX.md
├── labs/
│   └── OWASP-Juice-Shop.md
├── methodology/
│   ├── Rules-of-Engagement.md
│   └── Framework-Evaluation.md
├── reports/
│   └── templates/
└── references/
```

This structure is a proposal; the current README is a standalone guide and does not require these additional files.

## References

1. [Strix official GitHub repository](https://github.com/usestrix/strix) and [documentation](https://docs.strix.ai/)
2. [Shannon official GitHub repository](https://github.com/KeygraphHQ/shannon)
3. [PentAGI official GitHub repository](https://github.com/vxcontrol/pentagi) and [installation guide](https://github.com/vxcontrol/pentagi/blob/main/examples/guides/installation_configuration.md)
4. [PentestGPT official GitHub repository](https://github.com/GreyDGL/PentestGPT)
5. [HexStrike AI official GitHub repository](https://github.com/0x4m4/hexstrike-ai)
6. [Alias Robotics CAI archived repository](https://github.com/aliasrobotics/cai)
7. [Kali Linux Docker installation](https://www.kali.org/docs/containers/installing-docker-on-kali/)
8. [OWASP Juice Shop](https://owasp.org/projects/juice-shop)
9. [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
10. [MITRE Common Weakness Enumeration](https://cwe.mitre.org/)
11. [FIRST Common Vulnerability Scoring System](https://www.first.org/cvss/)
12. [Google Threat Intelligence Group: ARTEX and Friends](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks)
13. [Reuters: ARTEX original project withdrawal, October 9, 2026](https://www.reuters.com/world/china/chinese-developer-makes-artex-ai-agent-closed-source-after-korean-bank-hack-2026-10-09/)
14. [BaaRai/ARTEX community continuation](https://github.com/BaaRai/ARTEX) and [installation guide](https://github.com/BaaRai/ARTEX/blob/main/INSTALL.md)

## Disclaimer

This repository is intended for educational purposes, defensive security research, and authorized penetration testing. Agentic systems can execute unintended actions, expose sensitive information, generate inaccurate findings, and incur unexpected costs. A human operator is responsible for authorization, scope enforcement, validation, and remediation.

Installation and interface examples were reviewed against upstream documentation on December 8, 2026, but were not executed or independently benchmarked for this guide. Verify current releases, licenses, model requirements, and command syntax before deployment.
