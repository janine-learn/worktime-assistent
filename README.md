# 📊 AI-Driven Worktime, Holiday & Leave Tracker

A minimalist, single-page worktime tracking application featuring complete localization, data portability, and intuitive UX. This repository serves as a functional prototype and a comprehensive case study exploring the boundaries of rapid AI-assisted development (**Vibe Coding** via Codex).

## 🚀 Live Demo
👉 **[[Click here to open the live application][https://janine-learn.github.io/worktime-assistent]**

---

## 📋 Project Overview
As a Learning Specialist and Project Manager, understanding behavioral mechanics, user onboarding, and operational clarity is essential to modern workflow design. This application incorporates micro-interactions, responsive data layers, and multi-language support to bridge the gap between regional compliance and an engaging employee daily routine.

* **Role:** Product Owner, UX Designer, Prompt Engineer
* **Timeline:** June / July 2026
* **Methodology:** Iterative Prompting & Vibe Coding
* **Tech Stack:** HTML5, CSS3 (Flexbox/Grid), Vanilla JavaScript (ES6), LocalStorage API

---

## ✨ Key Features & Business Logic

### 1. Global Localization (EN/DE Toggle)
* **Instant Language Switching:** Seamlessly toggles the entire UI between English and German via a dedicated sidebar control, preserving active application states.

### 2. Gamified Micro-Interactions
* **Positive Reinforcement:** Integrated clean visual feedback elements, including a celebratory confetti canvas burst upon successful time entry saves, lowering operational fatigue through rewarding UX design.

### 3. Data Portability & Privacy-First Cache Architecture
* **Automatic Storage:** Leverages robust browser caching (`LocalStorage`) ensuring all logs, holiday entries, and quotas persist without requiring an external database.
* **Backup Bridge:** Features a dedicated **Export/Import utility** allowing users to download their data as a clean JSON package or sync it when switching devices and browsers.

### 4. Regional Holiday Automation (Berlin Compliance) & Leave Logic
* **Pre-loaded 11-Year Registry:** Natively integrates all statutory public holidays for Berlin (2025–2035), automatically adjusting weekly targets.
* **Multi-Day Leave Picker:** Easily logs entire vacation or sickness blocks, dynamically subtracting them from a customizable yearly vacation quota.

### 5. Calibrated "Workload-Ampel"
Features a high-contrast visual health tracker mapped to weekly capacities:
* 🟢 **Green (0% – 69%):** Safe progression / capacity available.
* 🟡 **Yellow (70% – 100%):** Active focusing zone / target alignment.
* 🔴 **Red (> 100%):** Threshold alert / overload warning.
