# Data Model (File Structure)

This document describes the file structure for the "Physical AI Book" content, which will be stored in Markdown files within a Docusaurus project.

## Directory Structure

The book's content will be organized in the `docs` directory of the Docusaurus project as follows:

```text
docs/
├── chapter1/
│   ├── _category_.json
│   ├── lesson1.md
│   ├── lesson2.md
│   └── lesson3.md
└── chapter2/
    ├── _category_.json
    ├── lesson1.md
    ├── lesson2.md
    └── lesson3.md
```

## File Descriptions

### `_category_.json`

-   This file is used by Docusaurus to define the metadata for a directory of documents.
-   It will contain the title of the chapter and its position in the sidebar.
-   Example for `chapter1/_category_.json`:
    ```json
    {
      "label": "Introduction to Physical AI",
      "position": 1
    }
    ```

### `lessonX.md`

-   Each `lessonX.md` file will contain the content for a single lesson.
-   The content will be written in Markdown.
-   Each lesson file will follow a consistent format, as defined in the specification:
    -   Introduction
    -   Hands-on exercise
    -   Summary
