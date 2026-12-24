# CodeCraft — C & C++ Learning IDE & Visualizer

**CodeCraft** is a free, ad-free, browser-based C and C++ IDE built for learning programming from the ground up. Unlike typical online compilers, CodeCraft enforces **pure manual coding**—no autocomplete and no auto-closing brackets or quotes—so you build real syntax muscle memory while debugging visually.

## Key Features

- **Dual Execution Modes**
  - **Interactive Terminal (Default):** Built-in browser interpreter with live interactive `cin`/`scanf` I/O and zero setup. Supports standard C and modern C++ features including classes, templates, STL containers and algorithms, lambdas, smart pointers (`unique_ptr`, `shared_ptr`, `weak_ptr`), move semantics, and C++17 structured bindings.
  - **Real Compiler (GCC & Clang):** Compiles and runs code against real GCC and Clang toolchains (via Wandbox and Compiler Explorer, or your own self-hosted backend) with configurable standards (**C11–C23**, **C++11–C++23**), optimization flags (`-O0` to `-O3`), warnings (`-Wall -Wextra`), and CLI arguments (`argv`).
- **Selective Line Visualizer:** Click any line number in the gutter (or `Shift+Click` a range) to set breakpoints and step through your code—inspecting variables, call stack frames, and heap memory only where you need it.
- **Multi-File Workspace & Diagnostics:** Organize projects across `.c`, `.cpp`, `.h`, and `.hpp` tabs with clickable compiler diagnostics and gutter error markers.
- **Zero-Install Single File:** Packaged as a self-contained HTML file—no build step, no accounts, and no ads.

## Quick Start

1. Clone or download this repository.
2. Open the HTML file directly in any modern browser (or deploy it to GitHub Pages).
3. Pick **C** or **C++** from the sidebar, write your code, and click **Run** or **Visualize**.

## Author

Created by **Adarsh** — [github.com/adarshsingh-ops](https://github.com/adarshsingh-ops)
