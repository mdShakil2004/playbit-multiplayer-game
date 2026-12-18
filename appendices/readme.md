# Playbit Appendices: Behind the Scenes

Welcome to the appendices for **Playbit**! This directory provides a behind-the-scenes look at the engineering, experimentation, and automation supporting the main application.

Explore materials covering different stages of development, from experimental gameplay prototypes to the tools used for localization and game content management.

These resources are intended to provide additional technical context, demonstrate development practices, and document experiments that complement the main application.

---

## Contents

This directory is organized into two main areas:

1. **Experimental Prototype** — A sensor-based gameplay experiment that was explored during development but is not integrated into the main application.
2. **Automation Pipeline** — Python scripts for localization, translation, and game content generation.

---

## Experimental Prototype: Sensor-Based Gameplay

The `experimental_game_level_hight` directory contains a standalone Flutter experiment exploring a sensor-based game mechanic inspired by *The Floor Is Lava*.

### Concept

The prototype explores using mobile device motion sensors to detect physical movement, such as jumping or raising a device, and translate those movements into gameplay interactions.

### What It Demonstrates

- Real-time sensor data collection in Flutter.
- Exploration of accelerometer and gyroscope measurements.
- Basic signal processing and movement detection.
- Challenges involving sensor noise, drift, and calibration.
- Converting physical movement into software-driven gameplay mechanics.

### Why It Is Experimental

This prototype was not integrated into the main Playbit application. Accuracy limitations and differences in mobile device hardware made the mechanic difficult to implement consistently across devices.

It remains available as an example of technical exploration, prototyping, and evaluating product ideas before integrating them into a production application.

**Explore:** See the `experimental_game_level_hight` directory for the prototype code and technical documentation.

---

## Automation Pipeline: Localization and Content Management

The `helper_scripts` directory contains Python utilities designed to simplify localization and game content management.

### Purpose

The scripts help automate repetitive content workflows, including translation, trivia retrieval, and AI-assisted question generation.

### Key Features

- **Automated Translation** — Translates application text and game content into more than 100 languages using third-party translation services.
- **AI-Assisted Content Generation** — Uses OpenAI models to generate logic puzzles and other game questions.
- **Trivia API Integration** — Retrieves trivia questions from external sources such as the Open Trivia Database (OpenTDB).
- **Content Management** — Helps maintain and update localized game content.

### How It Supports Playbit

The automation pipeline supports Playbit's internationalization workflow by reducing manual translation and content preparation tasks.

It also demonstrates how external APIs and Python scripts can be used alongside a Flutter application to manage multilingual content.

**Explore:** See the `helper_scripts` directory for the available scripts, dependencies, environment configuration, and setup instructions.

---

## How to Explore

- **Flutter Developers** — Explore `experimental_game_level_hight` to understand the challenges of using device sensors for interactive gameplay.
- **Backend and Automation Developers** — Explore `helper_scripts` to see how Python utilities and external APIs support content workflows.
- **AI Developers** — Review the AI-assisted content generation scripts and their integration into the content pipeline.
- **Contributors** — Use these materials to understand supporting experiments and tools before extending the project.

---

