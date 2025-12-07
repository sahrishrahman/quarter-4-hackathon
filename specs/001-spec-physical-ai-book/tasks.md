# Tasks: Physical AI Book

**Input**: Design documents from `specs/001-spec-physical-ai-book/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), data-model.md

**Tests**: No automated tests are required for this project. Manual testing will be performed.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

---

## Phase 1: Setup (Docusaurus Initialization)

**Purpose**: Project initialization and basic structure

- [X] T001 Initialize a new Docusaurus project in the `physical-ai-book` directory.
- [X] T002 [P] Configure `physical-ai-book/docusaurus.config.js` with the book's title, tagline, and theme.
- [X] T003 [P] Configure `physical-ai-book/sidebars.js` to define the sidebar structure.

---

## Phase 2: Foundational (Directory Structure)

**Purpose**: Core directory structure for the book's content.

- [X] T004 Create the `physical-ai-book/docs` directory.

---

## Phase 3: User Story 1 - Clear Book Structure (Priority: P1) 🎯 MVP

**Goal**: Create the file and directory structure for the book's chapters and lessons.

**Independent Test**: The file structure can be reviewed to ensure it matches the plan. The Docusaurus site can be built to verify the sidebar navigation.

### Implementation for User Story 1

- [X] T005 [US1] Create the `physical-ai-book/docs/chapter1` directory.
- [X] T006 [P] [US1] Create and configure `physical-ai-book/docs/chapter1/_category_.json`.
- [X] T007 [P] [US1] Create the `physical-ai-book/docs/chapter1/lesson1.md` file.
- [X] T008 [P] [US1] Create the `physical-ai-book/docs/chapter1/lesson2.md` file.
- [X] T009 [P] [US1] Create the `physical-ai-book/docs/chapter1/lesson3.md` file.
- [X] T010 [US1] Create the `physical-ai-book/docs/chapter2` directory.
- [X] T011 [P] [US1] Create and configure `physical-ai-book/docs/chapter2/_category_.json`.
- [X] T012 [P] [US1] Create the `physical-ai-book/docs/chapter2/lesson1.md` file.
- [X] T013 [P] [US1] Create the `physical-ai-book/docs/chapter2/lesson2.md` file.
- [X] T014 [P] [US1] Create the `physical-ai-book/docs/chapter2/lesson3.md` file.

**Checkpoint**: The basic structure of the book is now in place.

---

## Phase 4: User Story 2 - Consistent Lesson Format (Priority: P2)

**Goal**: Populate each lesson file with the standard lesson format.

**Independent Test**: A single lesson file can be reviewed to ensure it contains the standard sections (Introduction, Hands-on exercise, Summary).

### Implementation for User Story 2

- [X] T015 [P] [US2] Populate `physical-ai-book/docs/chapter1/lesson1.md` with the standard lesson format.
- [X] T016 [P] [US2] Populate `physical-ai-book/docs/chapter1/lesson2.md` with the standard lesson format.
- [X] T017 [P] [US2] Populate `physical-ai-book/docs/chapter1/lesson3.md` with the standard lesson format.
- [X] T018 [P] [US2] Populate `physical-ai-book/docs/chapter2/lesson1.md` with the standard lesson format.
- [X] T019 [P] [US2] Populate `physical-ai-book/docs/chapter2/lesson2.md` with the standard lesson format.
- [X] T020 [P] [US2] Populate `physical-ai-book/docs/chapter2/lesson3.md` with the standard lesson format.

**Checkpoint**: All lesson files now have a consistent structure.

---

## Phase 5: User Story 3 - Docusaurus Organization (Priority: P2)

**Goal**: Ensure the book is well-organized and navigable in Docusaurus.

**Independent Test**: The Docusaurus site can be built and reviewed to verify the sidebar navigation and search functionality.

### Implementation for User Story 3

- [X] T021 [US3] Build the Docusaurus site locally and verify that the sidebar navigation in `sidebars.js` correctly reflects the book structure.

**Checkpoint**: The Docusaurus site is well-organized and ready for content.

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Final review and deployment.

- [X] T022 Review the generated Docusaurus site for any issues.
- [X] T023 Deploy the site to a static hosting provider (manual step).

---

## Dependencies & Execution Order

- **Setup (Phase 1)**: Must be completed first.
- **Foundational (Phase 2)**: Depends on Setup.
- **User Stories (Phase 3-5)**: Depend on Foundational. They can be worked on sequentially or in parallel.
- **Polish (Phase N)**: Depends on all user stories being complete.

---

## Implementation Strategy

1.  Complete Phase 1 (Setup) and Phase 2 (Foundational).
2.  Complete Phase 3 (User Story 1) to create the book's structure.
3.  Complete Phase 4 (User Story 2) to populate the lesson files.
4.  Complete Phase 5 (User Story 3) to verify the organization.
5.  Complete Phase N (Polish) to finalize and deploy the book.
