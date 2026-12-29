# Contributing to Collate

Thank you for your interest in improving **Collate**!

## Core Design Constraints
1. **Single-file offline first:** The entire app must remain runnable from `index.html` without external CDNs, build pipelines, or network requests.
2. **Zero external dependencies:** Use clean vanilla HTML, CSS, and JavaScript.
3. **First-class multilingual support:** Test UI and text-handling changes with both Persian/Arabic (RTL) and English (LTR) files.

## Submitting Changes
1. Fork the repository and create a feature branch (`git checkout -b feat/your-feature`).
2. Test your changes directly in a browser with offline mode enabled.
3. Use clear commit messages (`feat:`, `fix:`, `docs:`).
4. Open a Pull Request describing the problem solved and how you tested it.