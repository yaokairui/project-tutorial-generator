# Project Tutorial Generator

A Claude Code skill that generates structured learning materials from any codebase.

## What It Does

Generates a three-tier learning material set from any project:

1. **Learning Guide** — A high-level roadmap with beginner, intermediate, and advanced phases
2. **Course Outline** — A detailed N-lesson curriculum organized into logical units
3. **Lesson Files** — Individual lesson files with structured content, code walkthroughs, and hands-on exercises

All output is written to a `Tutorial/` directory at the project root.

## Installation

### Using skills CLI (recommended)

```bash
npx skills add yaokairui/project-tutorial-generator -g
```

### Manual installation

```bash
git clone https://github.com/yaokairui/project-tutorial-generator.git \
  ~/.claude/skills/project-tutorial-generator
```

## Usage

Activate the skill with any of these trigger phrases:

- "make a tutorial for this project"
- "create a curriculum for this codebase"
- "generate learning materials"
- "write lesson content"

You can specify the number of lessons (default is 30):

> Generate a 15-lesson course for this codebase

Claude will then go through 4 phases:

1. Explore the project structure and source code
2. Generate a learning guide
3. Generate a course outline
4. Generate individual lesson files

### Output Structure

```
Tutorial/
├── learning-guide.md
├── course-outline.md
├── lesson-01.md
├── lesson-02.md
└── ...
```

## How It Works

This is a pure markdown skill — no code, no dependencies. The `SKILL.md` file contains instructions that Claude Code follows, and the `references/` directory contains templates for the generated documents.

## Language

The built-in templates use Chinese section headers by default. The skill will match the target project's language — if the project is in English, the output will be in English.

## License

[MIT](LICENSE)
