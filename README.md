# agent-test-system

Implements a full-stack pipeline and extensive testing framework for managing automated agents, data serialization, and real-time system performance monitoring.

## Overview

`agent-test-system` is a comprehensive framework designed to manage complex automated agent workflows across various layers, integrating robust serialization capabilities, real-time networking, and high-integrity testing protocols. The system functions as a full-stack pipeline, encompassing agent boot, core data processing, system interaction monitoring, and extensive unit, integration, and performance testing.

## Features

*   **Agent Management Pipeline:** Processes and manages automated agent lifecycles, handling initialization, state transitions, and response charting.
*   **Data Serialization and Handling:** Utilizes serialization utilities for robust data transfer and storage, managed via `data.json` and core serialization functions.
*   **Real-Time System Monitoring:** Implements Service-Sent Events (SSE) lifecycle management and streaming exports for real-time status updates.
*   **Core Geometric and Utility Calculation:** Contains logic for defining spatial relationships (`urdf_geometry.js`), generating unique identifiers, and measuring textual similarity.
*   **Network Communication:** Features fast URI handling and real-time data stream exports for inter-system communication.
*   **Real-time Performance Tracking:** Implements logic for system performance monitoring and service notification (e.g., CVE alerts).
*   **Full-Stack Testing:** Features an extensive testing suite for end-to-end flows, server testing, CLI execution, skill repository validation, and benchmark operations.
*   **Agent Service Layer:** Provides modular services including authentication scripts and specialized alert services.
*   **User Interface Components:** Includes front-end modules for displaying real-time data, such as system HUDs and dynamic views.

## Setup

The project is designed for a distributed environment, combining modules written in Node.js/JavaScript, Rust, and other scripting languages.

### Prerequisites

*   Node.js environment (for running JavaScript modules)
*   Rust environment / Cargo (if Rust modules are directly utilized)
*   Git installed

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/hsignet927/agent-test-system.git
    cd agent-test-system
    ```

2.  Install and configure dependencies appropriate for the module:
    *   For JavaScript modules, follow standard Node setup for importing `.js` files within the `src/` directories.
    *   Specific dependency installation (e.g., Rust) can be handled via `Cargo.toml`.

3.  Environment Configuration:
    Environment variables and runtime configurations should be managed via configuration files present in the root directory, such as `supabase_config.toml` and `zero_native.toml`.

4.  Run Tests and Benchmarks:
    Execution and validation of the built-in test framework is crucial for verifying the stability of the agent operations and serialization logic:
    ```bash
    # Example end-to-end testing (check specific test script locations based on requirements)
    node tests/e2e_kernel_tests.js
    node tests/test_fastify.js
    node benchmark_script.js
    ```

## Architecture

The system follows a modular design, separating system core logic, network functionalities, utility functions, and user interfaces. The hierarchy is generally organized as follows:

*   **`src/`**: Contains the core source code for the pipelines, agents, networking, core utilities, services, and UI components.
*   **`tests/`**: Houses all integrated testing scenarios, end-to-end tests, and individual functional checks.
*   **`svg`**: Contains supplemental graphical resources.
*   **Configuration Files**: `pyproject.toml`, `supabase_config.toml`, `Cargo.toml`, `zero_native.toml` define tool dependencies, build targets, and environment parameters.