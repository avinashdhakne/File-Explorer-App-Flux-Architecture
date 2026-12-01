# File Explorer — Flux Architecture

A desktop-style **file explorer** built in vanilla JavaScript. Folders and files live in one tree, and every change follows the **Flux** loop: a UI event becomes an action, the dispatcher delivers it to a single store, and the view re-renders from that store.

No React. No Redux. No build step.

**Live demo:** [avinashdhakne.github.io/File-Explorer-App-Flux-Architecture](https://avinashdhakne.github.io/File-Explorer-App-Flux-Architecture/)

[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Architecture](https://img.shields.io/badge/Architecture-Flux-7C3AED)](https://facebookarchive.github.io/flux/)
[![Demo](https://img.shields.io/badge/Demo-GitHub%20Pages-222)](https://avinashdhakne.github.io/File-Explorer-App-Flux-Architecture/)

---

## Why this project

Flux is usually introduced through a framework. This project shows the same idea with a few plain scripts and a UI people already understand: a folder tree.

You can add a file, add a folder, delete a node, or expand and collapse a folder. Each of those is an action. The store is the only place the tree is mutated. The view never edits the tree itself — it reads the store and paints the DOM again.

---

## Highlights for recruiters

| Focus | What this repo shows |
| --- | --- |
| Architecture | Hand-rolled Flux: actions, dispatcher, store, view |
| State | One hierarchical store, not scattered DOM state |
| UI | Windows-like explorer chrome: title bar, menus, path, tree, search pane |
| Delivery | Static GitHub Pages demo, zero dependencies |
| Scope | Small enough to read in one sitting, strict enough to show the pattern |

---

## How a click moves through the app

```text
User clicks an icon in the tree
        │
        ▼
Action creator (action.js)
  add-item | delete-item | toggle-item
        │
        ▼
Dispatcher.dispatch(action)
        │
        ▼
Store.handleActions
  walks the tree and updates state
        │
        ▼
View.init() → showHierarchy()
  clears #item-structure and paints the tree again
```

The wiring lives in `index.js`. On load, `sudoMain()` registers the store with the dispatcher, renders the first tree, and listens for clicks on add, delete, and toggle icons.

---

## What you can do

| Action | How | Result |
| --- | --- | --- |
| Add a file | Type a name, then click the add-file icon on a **folder** | New file node under that folder |
| Add a folder | Type a name, then click the add-folder icon on a **folder** | New folder node (starts collapsed) |
| Delete | Click the delete icon on a file or folder | Node is removed from its parent |
| Expand / collapse | Click the arrow on a folder | Children show or hide |

The tree starts with:

- `root` (folder)
  - `folder-1` (folder)
  - `file-1` (file)

New items get ids `item-3`, `item-4`, and so on. A file has `child: null`. A folder has `child: []`. Nesting is indented with `15px` per level.

The menu bar, path label, search box, results table, and footer count are part of the layout. Search still shows the placeholder row (“coming soon”) — the live behaviour is the tree.

---

## Repository map

| File | Flux role |
| --- | --- |
| `action.js` | Action creators. Builds `{ type, data }` and assigns the next id |
| `dispatcher.js` | Holds callbacks and fans each action out to them |
| `store.js` | Single source of truth. Handles `add-item`, `delete-item`, `toggle-item` |
| `operation.js` | Tree walks: find a node, mutate children, and build the row HTML |
| `view.js` | Reads the store and calls `showHierarchy()` |
| `index.js` | Bootstraps Flux and binds click handlers |
| `index.html` | Explorer window markup |
| `index.css` | Full-viewport dark UI |
| `static/` | Icons for folder, file, add, delete, search, expand |

---

## State shape

Each node looks like this:

```js
{
  id: "item-1",
  name: "folder-1",
  type: "folder",   // "folder" | "file"
  parent: "item-0", // null on root
  level: 1,
  toggle: false,    // true = children visible
  child: []         // null on a file
}
```

`findItem()` is a depth-first search used by add, delete, and toggle so the store never needs a flat index.

---

## Quick start

No install and no bundler.

```bash
git clone https://github.com/avinashdhakne/File-Explorer-App-Flux-Architecture.git
cd File-Explorer-App-Flux-Architecture
```

Open `index.html` in a browser, or use the [hosted demo](https://avinashdhakne.github.io/File-Explorer-App-Flux-Architecture/).

Scripts load in this order: `action.js` → `dispatcher.js` → `index.js` → `operation.js` → `store.js` → `view.js`. `body onload` calls `sudoMain()`.

---

## Project structure

```text
File-Explorer-App-Flux-Architecture/
├── index.html
├── index.css
├── index.js          # bootstrap + event → dispatch → render
├── action.js
├── dispatcher.js
├── store.js
├── operation.js      # tree mutations + DOM templates
├── view.js
└── static/           # icons
```

---

## Skills demonstrated

- Unidirectional data flow without a framework
- Separating intent (actions) from mutation (store) and rendering (view)
- Modeling a filesystem as a recursive tree
- Event delegation on dynamically rendered icons
- A static GitHub Pages front end with a clear module split

---

## Author

**Avinash Dhakne**  
GitHub: [@avinashdhakne](https://github.com/avinashdhakne)

---

## License

No license file is currently attached. Add an **MIT** (or similar) `LICENSE` if you want others to reuse the project.
