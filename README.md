🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# 🎮 Soc Ops — VS Code GitHub Copilot Agent Lab

> **Transform a Social Bingo app into something amazing using VS Code Agent Mode with GitHub Copilot.**

[![Java 21](https://img.shields.io/badge/Java-21-orange?logo=openjdk)](https://adoptium.net/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4-green?logo=springboot)](https://spring.io/projects/spring-boot)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-required-blue?logo=github)](https://github.com/features/copilot)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Soc Ops** is a hands-on workshop where you build and evolve a Social Bingo game — find people who match the questions and get 5 in a row! Along the way you'll master the full power of GitHub Copilot's agentic workflows.

🎮 **[Live Demo](https://copilot-dev-days.github.io/agent-lab-java/)** • 📚 **[Lab Guide](workshop/GUIDE.md)**

---

## 🎯 What You'll Learn

| # | Skill | Description |
|---|-------|-------------|
| 1 | **Context Engineering** | Teach AI about your codebase with workspace instructions |
| 2 | **Agentic Primitives** | Use background agents, cloud agents, and custom workflows |
| 3 | **Design-First Development** | Let AI iterate on UI while you guide the creative vision |
| 4 | **Test-Driven Development** | Build reliable features with TDD Red → Green → Refactor agents |

---

## 🚀 What You'll Build

Starting from a simple bingo card, you'll end up with:

- 🎨 **A fully redesigned UI** — choose your own theme (Cyberpunk Neon, Retro Terminal, Cozy Coffee Shop, and more)
- 🧩 **Custom quiz themes** — generate your own bingo questions with a Quiz Master agent
- ✅ **Scavenger Hunt mode** — a checklist view with progress meter, built with TDD
- 🃏 **Card Deck Shuffle mode** — tap to reveal a random question with a 3D flip animation

---

## 📚 Lab Guide

| Part | Title | Time | Description |
|------|-------|------|-------------|
| [**00**](workshop/00-overview.md) | Overview & Checklist | — | Prerequisites, goals, and quick checklist |
| [**01**](workshop/01-setup.md) | Setup & Context Engineering | 15 min | Configure your environment and teach the AI about your project |
| [**02**](workshop/02-design.md) | Design-First Frontend | 15 min | Redesign the UI with creative themes using Plan Mode |
| [**03**](workshop/03-quiz-master.md) | Custom Quiz Master | 10 min | Create your own quiz themes with a custom agent |
| [**04**](workshop/04-multi-agent.md) | Multi-Agent Development | 20 min | Build new features with TDD and design-focused agents |

> 📝 Lab guides are also available in the [`workshop/`](workshop/) folder for offline reading.

---

## ⚡ Quick Start

### Prerequisites

- [VS Code v1.107+](https://code.visualstudio.com/)
- [GitHub Copilot](https://github.com/features/copilot) (Pro, Business, or Enterprise)
- [Java 21 JDK](https://adoptium.net/) or higher
- [Apache Maven 3.9+](https://maven.apache.org/) (or use the included Maven Wrapper)

### Run

```bash
cd socops
./mvnw spring-boot:run
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.

### Build

```bash
cd socops
./mvnw clean package
```

### Test

```bash
cd socops
./mvnw test
```

> 💡 Deploying? Every push to `main` automatically publishes to GitHub Pages via GitHub Actions.

---

## 🔗 Resources

- 📺 [VS Code on YouTube](https://www.youtube.com/code)
- 📖 [GitHub Copilot Docs](https://code.visualstudio.com/docs/copilot/overview)
- 🌟 [Awesome Copilot](https://github.com/github/awesome-copilot)
