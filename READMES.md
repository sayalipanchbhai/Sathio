<div align="center">

# Sathio

**An AI-powered eldercare companion that keeps seniors safe, supported and connected.**

![Status](https://img.shields.io/badge/status-prototype-orange)
![Frontend](https://img.shields.io/badge/frontend-React-61DAFB?logo=react&logoColor=white)
![Backend](https://img.shields.io/badge/backend-Node.js-339933?logo=node.js&logoColor=white)
![AI](https://img.shields.io/badge/AI-assistant-8A2BE2)

</div>

---

## Table of Contents

1. [Overview](#overview)
2. [The Problem](#the-problem)
3. [Our Solution](#our-solution)
4. [Key Features](#key-features)
5. [Who Uses Sathio](#who-uses-sathio)
6. [System Flow](#system-flow)
7. [Student Care Corps](#student-care-corps)
8. [Tech Stack](#tech-stack)
9. [Getting Started](#getting-started)
10. [Project Structure](#project-structure)
11. [Safety and Privacy](#safety-and-privacy)
12. [Roadmap](#roadmap)
13. [Author](#author)

---

## Overview

Sathio (Hindi for *companion*) is an eldercare companion app that brings the **elder, their family and verified helpers** onto one platform. It combines medicine reminders, SOS alerts, caregiver verification and a family dashboard, with an AI assistant that keeps everything simple for seniors.

> **Status:** Working prototype. Not publicly launched and not a medical or emergency service.

## The Problem

- Many elders live alone or far from their children.
- Missed or wrong medicines can quickly become serious.
- In an emergency, help may not reach them in time.
- Families worry, but have little visibility into how their loved ones are doing.
- Finding a trustworthy person for small daily tasks is hard.

## Our Solution

Sathio connects three groups in one trusted system:

| Group | What they get |
|---|---|
| **Elders** | Simple reminders, one-tap SOS and a friendly AI companion |
| **Families** | Peace of mind through a live dashboard and instant alerts |
| **Verified helpers and students** | Meaningful, paid opportunities to support elders nearby |

## Key Features

| Feature | Description |
|---|---|
| Medicine Reminders | Timely, easy-to-follow alerts with confirmation back to family |
| SOS Alerts | One tap sends an emergency alert to family and caregivers |
| Caregiver Verification | Helpers are verified before they can be linked to an elder |
| Family Dashboard | One view of reminders, alerts and wellbeing updates |
| Student Care Corps | Verified students earn income by doing small tasks for elders |
| AI Companion | Conversational assistant for guidance and friendly interaction |

<!-- Mark any feature that is not built yet as "Planned". -->

## Who Uses Sathio

- **Elder:** receives reminders, triggers SOS, chats with the AI companion.
- **Family member:** monitors activity and receives alerts.
- **Verified caregiver or student:** accepts tasks and supports the elder in person.

## System Flow

```mermaid
flowchart LR
    E[Elder] -->|Reminders, SOS, Chat| A[Sathio App]
    A -->|Alerts and updates| F[Family Dashboard]
    A -->|Task requests| S[Verified Students and Caregivers]
    S -->|Task completed| A
    F -->|Monitors and requests help| A
```

## Student Care Corps

The Student Care Corps turns local students into a trusted support network for elders. Verified students can take up small tasks such as errands, tech help and companionship, and earn income in return. This gives elders reliable help nearby, gives students useful work, and gives families confidence because every helper is verified.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | Node.js |
| AI | LLM-based assistant with prompt engineering |
| Version Control | Git and GitHub |

## Getting Started

**Prerequisites:** Node.js 18 or newer.

```bash
git clone https://github.com/sayalipanchbhai/Sathio.git
cd Sathio
npm install
npm start
```

Open <http://localhost:3000>.

<!-- Change the repo name, port and commands to match your project. -->

## Project Structure

```text
client/      React frontend
server/      Node.js backend
assets/      Screenshots and images
README.md    Project documentation
```

<!-- Replace with your real folder structure. -->

## Safety and Privacy

Sathio deals with sensitive information, so safety comes first.

- This prototype uses **demo data only**. Do not enter real medical or personal details.
- Helpers must be **verified** before being linked to an elder.
- Before a real launch, the app needs managed authentication, a secure database, informed consent from elders and families, and proper background verification.
- Raw passwords should never be stored in the app.

## Roadmap

- [x] Concept and feature design
- [x] Competitor research
- [ ] Core prototype: reminders, SOS and family dashboard
- [ ] Caregiver verification flow
- [ ] AI companion integration
- [ ] Student Care Corps pilot
- [ ] User testing with elders and families
- [ ] Public launch

<!-- Tick the boxes for what you have actually finished. -->

## Author

Built by **[Sayali Panchbhai](https://github.com/sayalipanchbhai)**, BTech student (Product Management and Entrepreneurship) at Polaris School of Technology, Bangalore.

---

<div align="center">

*Built with care for the people who cared for us.*

</div>
