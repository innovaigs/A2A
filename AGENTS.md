# Agent Development Guidelines

This document provides instructions and conventions for developing and maintaining the agents in this repository, particularly the Sales Automation System.

## General Principles

1.  **Follow the Plan**: Always have a clear plan before making changes. Use the `set_plan` tool to articulate your plan and get user approval.
2.  **Verify Your Work**: After every modification, use tools like `read_file`, `ls`, or `grep` to verify that your changes were applied correctly.
3.  **Test Everything**: Before submitting, run all relevant tests to ensure that your changes are correct and do not introduce any regressions.
4.  **Stay within Scope**: The `sales_system` is located in `samples/python/agents/sales_system`. All development for this system should be contained within this directory.

## Sales System Architecture

The Sales Automation System is a multi-agent system built on the A2A protocol. Each agent has a specific role and a set of capabilities. Refer to the `README.md` in each agent's directory for more details on its function.

-   **Location**: `samples/python/agents/sales_system/`
-   **Structure**: The system is divided into individual agent directories, an `orchestration` directory for coordination, a `data` directory for shared state, and a `docs` directory for documentation.

## Running Tests

[Instructions on how to run tests will be added here once the test framework is established.]
