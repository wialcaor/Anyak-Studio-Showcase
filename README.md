# Anyak Studio: Generative Brand & Content Automation SaaS

An enterprise-grade, high-fidelity social media and brand automation platform powered by edge machine learning and multimodal generative AI orchestration.

---

## 🚀 Overview

Anyak Studio is a modern SaaS platform designed to automate high-fidelity brand assets, social media content, and digital graphics. By combining modern web technologies (Next.js 15, Fabric.js), edge machine learning (ONNX Runtime Web), and multimodal AI orchestration (Google Genkit, Gemini API, Firebase Cloud Functions), Anyak Studio translates brand guidelines and visual references into fully interactive, editable canvas compositions.

> [!NOTE]  
> This repository serves as a **public architectural showcase** and technical whitepaper for the private Anyak Studio codebase. It details the engineering achievements, client-side ML pipelines, and cloud orchestrations that power the platform.

---

## 📺 Technical Demo (Loom)
[![Watch the Demo](https://img.shields.io/badge/Loom-Demo--Walkthrough-blue?style=for-the-badge&logo=loom)](https://www.loom.com/share/2feb6e7ccc2b4913bf81fb0a8d713d7e)

---

## 🏗️ System Architecture

The following diagram illustrates the high-level data flow and component interactions within Anyak Studio, demonstrating how client-side ML coordinates with cloud generative pipelines.

<img width="8038" height="2814" alt="Next js Client Application-2026-06-12-024510" src="https://github.com/user-attachments/assets/d1f3b7f1-3a46-4938-b2e9-4a182f14f472" />

---

## 🛠️ Key Technical Implementations & Architecture

### 1. Client-Side Edge ML Layout Detection
Traditional AI systems process image deskewing and text boundary detection on server clusters, leading to high API costs, increased latency, and privacy concerns. Anyak Studio solves this by executing deep learning models directly inside the user's browser.
*   **Edge Inference:** Utilizes **ONNX Runtime Web** to run the PP-OCRv4 detection model locally on the client.
*   **Mathematical Alignment:** Performs client-side **Principal Component Analysis (PCA)** calculations directly on the canvas coordinates to detect text boundaries and compute precise angles for automated image deskewing.
*   **Engineering Impact:** Achieved **$0 server cost** for layout pre-processing, cut processing latency to sub-second speeds, and eliminated the need to transmit raw user data to third-party APIs for OCR alignment.

### 2. Multimodal AI Layout Orchestration
Generating visual compositions with generative models usually suffers from coordinate overlap, bad spatial relations, and structured rendering errors. Anyak Studio leverages **Google Genkit** to orchestrate LLM workflows and enforce strict guarantees.
*   **Type-Safe Orchestration:** Built with Google Genkit to natively support TypeScript and strict schema validation, ensuring all LLM outputs match expected visual hierarchies before rendering.
*   **Visual-to-Layout Translation:** Interprets style guides, visual templates, and image elements into exact canvas placements, eliminating overlaps.
*   **Zero-Regen Canvas Editing:** Unlike platforms that output flat static images requiring complete regenerations for edits, the orchestrated pipeline separates content layout from styling, feeding structured parameters into an editable **Fabric.js** canvas object model.

### 3. Serverless Headless Rendering Pipeline
To translate client-side, interactive Canvas compositions into high-quality exported image and video formats, the platform offloads rendering tasks to a dedicated backend microservice.
*   **Serverless Browser Isolation:** Deploys **Puppeteer & Chromium** on Firebase Cloud Functions, allowing the backend to dynamically spin up headless browsers on demand.
*   **Reliable State Replication:** Replicates the exact Fabric.js canvas state on the server, ensuring visual parity between the user's interactive editor and the final high-resolution export.
*   **Asynchronous Processing:** Multi-tenant queueing system handles image snapshots, PDF renders, and video composition tasks without blocking the main application thread.

### 4. Specialized Media Pipelines & Infrastructure
*   **Local Audio Synthesis:** Runs Kokoro-js TTS models in the client browser using Web Workers to prevent main UI thread blocking, enabling offline-capable audio narration.
*   **Video Orchestration:** Churns out rich media content by combining dynamic image layers, overlays, and generated audio tracks via backend **FFmpeg** processing.
*   **High-Velocity Visuals:** Interfaces with the **Runware SDK** to leverage high-performance GPU clusters for generating reference imagery at minimal latency.
*   **Multi-Tenant Security:** Employs robust **Firebase Security Rules** ensuring strict data isolation, restricting cross-tenant database access and enforcing secure asset ownership.

---

## 💻 Tech Stack Summary

*   **Frontend:** Next.js 15, TypeScript, TailwindCSS, Fabric.js (HTML5 Canvas API)
*   **Database & Cloud:** Firebase (Auth, Firestore, Cloud Functions, Cloud Storage)
*   **Machine Learning (Edge & Cloud):** ONNX Runtime Web, Transformers.js, Google Genkit, Gemini API
*   **DevOps & Automation:** Puppeteer (Headless Chromium), FFmpeg, Git

