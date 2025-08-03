# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Common Development Commands

- **Start development server**: `npm run dev` (starts Python HTTP server on port 3000)
- **No build/test/lint commands defined** in package.json - check individual project directories for specific commands

## High-Level Architecture

This repository contains a multi-language, multi-project codebase with the following key areas:

### Core Technologies
- **Python**: Primary backend language with FastAPI, various AI/ML frameworks
- **JavaScript/Node.js**: Frontend and automation scripts
- **Shell Scripts**: Deployment and automation tooling
- **DNA Lang**: Custom domain-specific language files (.dna extension)

### Major Project Areas

1. **SHIFT-AI Platform** (`README.md` describes it as "Bleeding Edge Dev Environment")
   - Supports FastAPI, Pinecone, Redis, Multi-Agent, Real LLM orchestration
   - Main entry point appears to be various Python files like `main.py`, `app.py`

2. **DNA Language Ecosystem** 
   - Custom `.dna` files throughout the repository
   - DNA language appears to be a domain-specific programming language
   - Multiple deployment and validation scripts for DNA organisms

3. **Security and Defense Systems**
   - Multiple security analysis tools (`security_analyzer.py`, `threat_dashboard.py`)
   - DARPA-related quantum systems and defense platforms
   - Network monitoring and threat detection capabilities

4. **Trading and Financial Systems**
   - Quantum trading algorithms and market integration
   - CashApp and Stripe integrations
   - Real-time market data processing

5. **Deployment Infrastructure**
   - Extensive shell script automation for deployments
   - Google Cloud Platform integration
   - Docker and containerization support
   - Multiple environment configurations (production, development)

### Key File Patterns
- `.dna` files: Domain-specific DNA language programs
- `*-deploy*.sh`: Deployment automation scripts
- `quantum_*.py`: Quantum computing and algorithm implementations  
- `*_dashboard.*`: Web interfaces and monitoring tools
- `DARPA_*`: Defense-related systems and protocols

### Project Structure Notes
- No centralized build system - individual components may have their own build processes
- Heavy use of automation scripts for deployment and management
- Multi-agent AI systems with various specialized components
- Integration with external APIs (CashApp, Stripe, Google Cloud, etc.)

## Development Workflow
- The codebase appears to be research/experimental in nature
- Multiple parallel development tracks (AI, quantum, security, trading)
- Extensive use of proof-of-concept and validation scripts
- Strong focus on automated deployment and infrastructure management