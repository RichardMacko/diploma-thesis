# Custom Refactor Extension

VS Code extension for experimenting with AI-assisted refactoring approaches and custom code transformations.

The project explores multiple approaches to implementing refactoring operations inside VS Code, including integration of existing refactors, AST-based transformations, LLM-generated implementations, and direct LLM-driven code transformations.

## Features

### Existing Refactor Integration
- Integration of existing VS Code and TypeScript refactoring operations
- Programmatic invocation of built-in refactors
- Reuse of existing VS Code Code Actions infrastructure

Examples:
- Extract Function
- Inline Variable
- Rename Variable
- Extract Variable

---

### Custom AST-based Refactorings
- Custom refactoring implementations using AST transformations
- Proof-of-concept transformations for Shell Script

Examples:
- Replace String
- Replace Number

---

### LLM-generated Refactor Implementations
- Generation of refactoring implementations using LLMs
- YAML-based refactor specifications
- Experimental automated generation of transformation logic

Examples:
- Consolidate Conditional
- Convert If to Case
- Extract Constant

---

### Direct LLM Transformations
- Runtime AI-powered refactoring transformations
- Refactor selection through QuickPick menu
- VS Code diff preview integration before applying changes

Examples:
- Split Variable
- Remove Flag Argument
- Replace Nested Conditional with Guard Clauses

---

### Code Smell Based Filtering
- Filtering of available refactorings based on detected code smell annotations
- Mapping between code smells and relevant refactoring operations
- Extensible refactor catalog system

---

## Supported Languages

Current experiments and prototype implementations target:
- JavaScript
- TypeScript
- Python
- Shell Script

## Architecture Overview

The extension integrates with VS Code through:
- Code Actions
- Custom Commands
- QuickPick menus
- Diff Preview API
- Language-specific refactor providers

The project combines:
- existing VS Code refactoring tooling,
- custom AST transformations,
- AI-generated refactor implementations,
- direct LLM-based code transformations.

## Installation and Development

### Clone Repository

```bash
git clone <repository-url>
cd custom-refactor-extension
```

### Install Dependencies

```bash
npm install
```

### Compile Extension

```bash
npm run compile
```

### Open in VS Code

```bash
code .
```

### Run Extension Development Host

Press `F5` inside VS Code.

This opens a new Extension Development Host window with the extension activated.

## Usage

1. Open a supported source file
2. Select code
3. Open:
   - Right Click → Refactor
   - or Code Actions menu
4. Choose one of the available custom refactoring operations

Some AI-assisted refactorings may additionally:
- open QuickPick selection menus,
- generate preview diffs,
- invoke external LLM providers.

## Project Goals

The project focuses on exploring:
- integration of classical and AI-assisted refactoring approaches,
- extensibility of VS Code refactoring workflows,
- generation of refactoring logic using LLMs,
- practical limitations of AI-based code transformations.

## Known Limitations

- Many refactorings are still experimental or proof-of-concept implementations
- Some LLM-generated transformations may produce inconsistent results
- AST-based transformations are often language-specific
- Direct LLM transformations require repeated model invocation

## Release Notes

### 0.0.1
- Initial prototype release
- VS Code Code Actions integration
- Basic refactor catalog
- Initial AI-assisted refactoring experiments
