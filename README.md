# agent-flow-nexus

A modular framework for defining agent protocols, visualizing workspace states, and controlling end-to-end functional workflows.

## Overview

`agent-flow-nexus` is a unified and modular framework designed to manage the complexity of advanced agent-based systems. It provides the core scaffolding necessary to define communication protocols for agents, visualize the dynamic state of the workspace during execution, and orchestrate complex, end-to-end functional workflows.

By combining core logic, network services, database persistence, and an intuitive User Interface (UI), this repository provides the components needed to build sophisticated and controllable multi-agent applications.

## Features

*   **Modular Agent Protocols:** Definition of standardized protocols for agents to communicate effectively.
*   **Workspace State Visualization:** Tools to render and visualize the current state and progression of the workspace within workflows.
*   **End-to-End Workflow Control:** Mechanisms to define, execute, and monitor complete functional workflows between agents.
*   **Agent Management:** Core logic for calculating dependencies, tracking agent status, and managing module relationships.
*   **Data Persistence:** Repository layers for tracking workspace history and sequence statistics.
*   **Network Service Integration:** Support for external service interactions through specialized cluster and terminal instance services.
*   **Rich User Interface:** Components for displaying data and managing operations, including detailed layout for charts, input bars, approval controls, and bottom sheets.

## Getting Started

Due to the modular nature of the framework, the full setup requires configuring the core modules, defining agent protocols, and integrating the UI state logic.

### Prerequisites

*   Node.js or TypeScript environment
*   Node.js or modern JavaScript runtime

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/brzdev8/agent-flow-nexus.git
    cd agent-flow-nexus
    ```

2.  Install dependencies:
    (Note: Specific dependency installation steps for development might be determined by the contents of `pyproject.toml`, but typically run `npm install` or equivalent build commands for TypeScript/React projects.)

### Running Development Environment

The project is structured around TypeScript for core logic, Python dependencies (`pyproject.toml`), database interactions, and a frontend interface based on rich React components. Development typically involves setting up an appropriate build process to handle both API definitions and UI state presentation.

## Project Structure

The application is divided into several modules focusing on specific functionalities:

*   **`src/core/`**: Houses the central logic, including agent status tracking, dependency calculations, module management, and functional computations.
*   **`src/ui/`**: Contains all the front-end components necessary for visualizing workspace data, handling user input, and controlling workflow approval steps (e.g., File Sheets, Chart components, Input Bars).
*   **`src/api/`**: Defines the formal types for Agent Protocol communication.
*   **`src/network/`**: Handles external service connectivity and agent cluster management.
*   **`src/db/`**: Contains repositories for persisting workspace history and sequence operational statistics.
*   **`config.ts`**: Central configuration settings for the framework.