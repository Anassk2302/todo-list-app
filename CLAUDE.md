# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a simple vanilla JavaScript to-do list application with no build process or dependencies. It runs directly in the browser by opening `index.html`.

## Running the Application

Open `index.html` in any web browser. No build step, server, or dependencies required.

## Architecture

**Client-side only application** with three files:

- `index.html` - Single-page app structure with input field, add button, and task list container
- `script.js` - All application logic and state management
- `style.css` - Complete styling including gradient background, animations, and responsive layout

**State Management:**
- Tasks stored in-memory in `tasks` array (script.js:1)
- Persistence via browser localStorage using `saveTasks()` and `loadTasks()` functions
- Task object structure: `{text: string, completed: boolean}`

**Data Flow:**
1. `loadTasks()` runs on page load to hydrate state from localStorage
2. User actions (add/toggle/delete) modify the `tasks` array
3. `saveTasks()` persists to localStorage
4. `renderTasks()` rebuilds entire task list DOM from current state

**UI Rendering:**
- Full re-render approach: `renderTasks()` clears and rebuilds the entire `#taskList` on every state change
- DOM elements created programmatically with event listeners attached inline
- Task completion styling handled via `.completed` CSS class

## Key Implementation Details

**Event Handling:**
- Add button click and Enter key press both trigger `addTask()`
- Checkbox changes call `toggleTask(index)`
- Delete buttons call `deleteTask(index)`
- Event listeners attached during render in script.js:30, 39

**LocalStorage:**
- Key: `'tasks'`
- Value: JSON stringified array of task objects
- No data migration or versioning strategy
