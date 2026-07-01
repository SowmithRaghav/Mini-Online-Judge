# Mini Online Judge Backend Engine

A lightweight execution backend utilizing a C++ REST API framework to securely process and evaluate untrusted code submissions via process sandboxing.

## Tech Stack & Tools
- Language: C++17
- Framework: Crow C++ REST API
- Subsystems: POSIX System Calls (fork, execvp)
- Parser: nlohmann/json

## Directory Structure

```text
├── src/
│   └── engine.cpp    # API routing & process sandboxing
└── README.md
