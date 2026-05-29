<!-- l10n-sync: source-file="README.md" -->
# 🎮 Soc Ops — VS Code GitHub Copilot Agent Lab

> **Transforma una app de Social Bingo en algo increíble usando el Modo Agente de VS Code con GitHub Copilot.**

[![Java 21](https://img.shields.io/badge/Java-21-orange?logo=openjdk)](https://adoptium.net/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4-green?logo=springboot)](https://spring.io/projects/spring-boot)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-required-blue?logo=github)](https://github.com/features/copilot)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Soc Ops** es un taller práctico donde construyes y evolucionas un juego de Social Bingo — ¡encuentra personas que coincidan con las preguntas y consigue 5 en línea! En el camino, dominarás el poder completo de los flujos de trabajo agénticos de GitHub Copilot.

🎮 **[Demo en Vivo](https://copilot-dev-days.github.io/agent-lab-java/)** • 📚 **[Guía del Lab](workshop/es/GUIDE.md)**

---

## 🎯 Lo Que Aprenderás

| # | Habilidad | Descripción |
|---|-----------|-------------|
| 1 | **Ingeniería de Contexto** | Enseña a la IA sobre tu proyecto con instrucciones de workspace |
| 2 | **Primitivas Agénticas** | Usa agentes de fondo, agentes en la nube y flujos personalizados |
| 3 | **Desarrollo Frontend Orientado al Diseño** | Deja que la IA itere sobre la UI mientras tú guías la visión creativa |
| 4 | **Desarrollo Guiado por Tests** | Construye funcionalidades confiables con los agentes TDD Rojo → Verde → Refactor |

---

## 🚀 Lo Que Construirás

Partiendo de un simple cartón de bingo, terminarás con:

- 🎨 **Una UI completamente rediseñada** — elige tu propio tema (Cyberpunk Neon, Terminal Retro, Café Acogedor y más)
- 🧩 **Temas de preguntas personalizadas** — genera tus propias preguntas de bingo con un agente Quiz Master
- ✅ **Modo Búsqueda del Tesoro** — una vista de lista con medidor de progreso, construida con TDD
- 🃏 **Modo Mazo de Cartas** — toca para revelar una pregunta aleatoria con animación 3D

---

## 📚 Guía del Lab

| Parte | Título | Tiempo | Descripción |
|-------|--------|--------|-------------|
| [**00**](workshop/es/00-overview.md) | Descripción General y Lista de Verificación | — | Requisitos previos, objetivos y lista rápida |
| [**01**](workshop/es/01-setup.md) | Configuración e Ingeniería de Contexto | 15 min | Configura tu entorno y enseña a la IA sobre tu proyecto |
| [**02**](workshop/es/02-design.md) | Desarrollo Frontend Orientado al Diseño | 15 min | Rediseña la UI con temas creativos usando el Modo Plan |
| [**03**](workshop/es/03-quiz-master.md) | Quiz Master Personalizado | 10 min | Crea tus propios temas de preguntas con un agente personalizado |
| [**04**](workshop/es/04-multi-agent.md) | Desarrollo Multi-Agente | 20 min | Construye nuevas funcionalidades con TDD y agentes de diseño |

> 📝 Las guías del lab también están disponibles en la carpeta [`workshop/es/`](workshop/es/) para lectura sin conexión.

---

## ⚡ Inicio Rápido

### Requisitos Previos

- [VS Code v1.107+](https://code.visualstudio.com/)
- [GitHub Copilot](https://github.com/features/copilot) (Pro, Business o Enterprise)
- [Java 21 JDK](https://adoptium.net/) o superior
- [Apache Maven 3.9+](https://maven.apache.org/) (o usa el Maven Wrapper incluido)

### Ejecutar

```bash
cd socops
./mvnw spring-boot:run
```

Luego abre [http://localhost:8080](http://localhost:8080) en tu navegador.

### Compilar

```bash
cd socops
./mvnw clean package
```

### Pruebas

```bash
cd socops
./mvnw test
```

> 💡 ¿Desplegando? Cada push a `main` publica automáticamente en GitHub Pages mediante GitHub Actions.

---

## 🔗 Recursos

- 📺 [VS Code en YouTube](https://www.youtube.com/code)
- 📖 [Documentación de GitHub Copilot](https://code.visualstudio.com/docs/copilot/overview)
- 🌟 [Awesome Copilot](https://github.com/github/awesome-copilot)
