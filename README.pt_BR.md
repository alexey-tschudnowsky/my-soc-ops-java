<!-- l10n-sync: source-file="README.md" -->
# 🎮 Soc Ops — VS Code GitHub Copilot Agent Lab

> **Transforme um app de Social Bingo em algo incrível usando o Modo Agente do VS Code com GitHub Copilot.**

[![Java 21](https://img.shields.io/badge/Java-21-orange?logo=openjdk)](https://adoptium.net/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4-green?logo=springboot)](https://spring.io/projects/spring-boot)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-required-blue?logo=github)](https://github.com/features/copilot)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Soc Ops** é um workshop prático onde você constrói e evolui um jogo de Social Bingo — encontre pessoas que correspondam às perguntas e faça 5 em linha! Ao longo do caminho, você dominará todo o poder dos fluxos de trabalho agênticos do GitHub Copilot.

🎮 **[Demo ao Vivo](https://copilot-dev-days.github.io/agent-lab-java/)** • 📚 **[Guia do Lab](workshop/pt_BR/GUIDE.md)**

---

## 🎯 O Que Você Vai Aprender

| # | Habilidade | Descrição |
|---|------------|-----------|
| 1 | **Engenharia de Contexto** | Ensine a IA sobre o seu projeto com instruções de workspace |
| 2 | **Primitivas Agênticas** | Use agentes em segundo plano, agentes na nuvem e fluxos personalizados |
| 3 | **Desenvolvimento Frontend Design-First** | Deixe a IA iterar na UI enquanto você guia a visão criativa |
| 4 | **Desenvolvimento Orientado a Testes** | Construa funcionalidades confiáveis com os agentes TDD Vermelho → Verde → Refatorar |

---

## 🚀 O Que Você Vai Construir

Partindo de um simples cartão de bingo, você terminará com:

- 🎨 **Uma UI completamente redesenhada** — escolha seu próprio tema (Cyberpunk Neon, Terminal Retrô, Café Aconchegante e mais)
- 🧩 **Temas de perguntas personalizadas** — gere suas próprias perguntas de bingo com um agente Quiz Master
- ✅ **Modo Caça ao Tesouro** — uma visualização em lista com medidor de progresso, construída com TDD
- 🃏 **Modo Baralho de Cartas** — toque para revelar uma pergunta aleatória com animação 3D

---

## 📚 Guia do Lab

| Parte | Título | Tempo | Descrição |
|-------|--------|-------|-----------|
| [**00**](workshop/pt_BR/00-overview.md) | Visão Geral & Lista Rápida | — | Pré-requisitos, objetivos e lista de verificação |
| [**01**](workshop/pt_BR/01-setup.md) | Configuração & Engenharia de Contexto | 15 min | Configure seu ambiente e ensine a IA sobre o projeto |
| [**02**](workshop/pt_BR/02-design.md) | Frontend Design-First | 15 min | Redesenhe a UI com temas criativos usando o Modo Plano |
| [**03**](workshop/pt_BR/03-quiz-master.md) | Quiz Master Personalizado | 10 min | Crie seus próprios temas de perguntas com um agente personalizado |
| [**04**](workshop/pt_BR/04-multi-agent.md) | Desenvolvimento Multi-Agente | 20 min | Construa novas funcionalidades com TDD e agentes de design |

> 📝 Os guias do lab também estão disponíveis na pasta [`workshop/pt_BR/`](workshop/pt_BR/) para leitura offline.

---

## ⚡ Início Rápido

### Pré-requisitos

- [VS Code v1.107+](https://code.visualstudio.com/)
- [GitHub Copilot](https://github.com/features/copilot) (Pro, Business ou Enterprise)
- [Java 21 JDK](https://adoptium.net/) ou superior
- [Apache Maven 3.9+](https://maven.apache.org/) (ou use o Maven Wrapper incluído)

### Executar

```bash
cd socops
./mvnw spring-boot:run
```

Em seguida, abra [http://localhost:8080](http://localhost:8080) no seu navegador.

### Build

```bash
cd socops
./mvnw clean package
```

### Testes

```bash
cd socops
./mvnw test
```

> 💡 Fazendo deploy? Cada push para `main` publica automaticamente no GitHub Pages via GitHub Actions.

---

## 🔗 Recursos

- 📺 [VS Code no YouTube](https://www.youtube.com/code)
- 📖 [Documentação do GitHub Copilot](https://code.visualstudio.com/docs/copilot/overview)
- 🌟 [Awesome Copilot](https://github.com/github/awesome-copilot)
