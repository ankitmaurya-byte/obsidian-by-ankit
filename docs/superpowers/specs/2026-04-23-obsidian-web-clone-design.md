# Obsidian Web Clone — Design Spec

**Date:** 2026-04-23
**Status:** Approved for planning

## Goal

A browser-based Obsidian clone that reads a user's GitHub repo (treated as an Obsidian vault), renders and edits markdown notes with Obsidian-parity features, and commits edits back to GitHub.

## Non-Goals (MVP)

- Graph view, canvas, daily notes templates, command palette plugins
- Third-party plugin API
- Mobile / tablet (desktop only, min-width 1024px)
- OAuth sign-in (user supplies Personal Access Token)
- Multi-vault simultaneous editing
- CSS snippet injection from `.obsidian/snippets/`
- Real-time collaboration

## Locked Decisions

| # | Decision | Value |
|---|----------|-------|
| 1 | Feature tier | Core parity: wikilinks, backlinks, tags, frontmatter, live-preview edit, file-tree + search |
| 2 | Auth | GitHub Personal Access Token, stored in localStorage |
| 3 | Tech stack | Vite + React + TypeScript SPA |
| 4 | Editor | CodeMirror 6 with live-preview decorations |
| 5 | Save model | Manual `Cmd+S` commits per file via GitHub API |
| 6 | Vault layout | Repo root = vault root |
| 7 | Attachments | Paste/drop upload to `attachments/` (path read from `.obsidian/app.json` if present) |
| 8 | Theme | Dark + light toggle, system-preference aware |
| 9 | Responsiveness | Desktop only, min-width 1024px |
| 10 | Hosting | Vercel static SPA |
| 11 | Search | Quick switcher (Cmd+O) over filenames + full-text (Cmd+Shift+F) via MiniSearch |

## Architecture

Pure client SPA. No backend. GitHub REST API is the storage layer.

```
Browser (Vite SPA)
  ├─ UI layer: React + CSS modules
  ├─ Editor: CodeMirror 6 (markdown + custom extensions)
  ├─ State: Zustand slices (vault, tabs, settings, search)
  ├─ Storage:
  │    ├─ localStorage → PAT, settings, theme, draft buffers
  │    ├─ IndexedDB → cached blobs, MiniSearch index
  │    └─ In-memory → open buffers, dirty state
  └─ Network: fetch → api.github.com (PAT in Authorization header)
```

**Conflict model:** every file load stores the blob `sha`. On save, same `sha` is sent in the `PUT` body. If upstream changed, GitHub returns 409; UI opens a conflict modal (keep mine / fetch theirs / manual merge).

## Components

```
<App>
├── <Shell>                       layout grid: sidebar | main | right-panel
│   ├── <Ribbon>                  left icon bar (files, search, settings)
│   ├── <LeftSidebar>
│   │   ├── <FileExplorer>        tree, context menu (new/rename/delete)
│   │   ├── <SearchPanel>         full-text results
│   │   └── <TagsPanel>           flat tag list w/ counts
│   ├── <TabBar>                  open files, close/reorder
│   ├── <EditorPane>
│   │   └── <MarkdownEditor>      CM6 host
│   ├── <RightSidebar>
│   │   ├── <BacklinksPanel>
│   │   └── <OutlinePanel>
│   └── <StatusBar>               word count, sync state, branch
├── <CommandPalette>               Cmd+P
├── <QuickSwitcher>                Cmd+O
├── <ConflictModal>                on 409
├── <SettingsModal>                PAT, repo, theme, attachment path
└── <OnboardingScreen>             first-run
```

**Supporting modules:**

| Path | Responsibility |
|------|---------------|
| `lib/github.ts` | REST wrappers: `getTree`, `getBlob`, `putFile`, `deleteFile`. Parses rate-limit headers. |
| `lib/vault.ts` | In-memory vault model. Path helpers, SHA tracking. |
| `lib/markdown.ts` | `remark` pipeline for rendering and AST traversal. |
| `lib/wikilinks.ts` | Parse `[[...]]`, resolve title → path, build reverse backlink index. |
| `lib/search.ts` | MiniSearch wrapper + IndexedDB persistence. |
| `lib/attachments.ts` | Upload paste/drop blobs, filename generation, resolve `![[...]]`. |
| `lib/commands.ts` | Command registry shared between palette and shortcuts. |
| `lib/storage.ts` | Typed localStorage + IndexedDB helpers. |
| `lib/rateLimit.ts` | Header parsing, banner state. |
| `lib/editor/*` | CM6 extensions: wikilink autocomplete & decoration, markdown live-preview, image embed, paste handler, frontmatter fold. |
| `store/*` | Zustand slices (vault, tabs, settings, search). |

**Boundary rule:** UI components read from store; store mutations call `lib/*`. No component calls GitHub directly.

## Data Flows

### Flow A — Connect vault (first run)

1. User enters PAT + `owner/repo` in `<OnboardingScreen>`.
2. Validate PAT: `GET /user`. Abort on 401.
3. `GET /repos/{o}/{r}` to resolve default branch.
4. `GET /repos/{o}/{r}/git/trees/{branch}?recursive=1` → paths + SHAs into vault store.
5. Attempt `GET /contents/.obsidian/app.json`; parse `attachmentFolderPath` if present (default `attachments/`).
6. Build initial wikilink index from file names.
7. Idle-time: fetch `.md` blobs, persist to IndexedDB, feed MiniSearch index.
8. Render shell.

### Flow B — Open file

1. Click tree node → look up path in vault store (has `sha`).
2. Check IndexedDB cache keyed on `sha`. Hit → load local.
3. Miss → `GET /repos/{o}/{r}/git/blobs/{sha}`, decode base64 UTF-8, cache.
4. Open new tab in tabs store, set buffer.
5. Mount CM6 with buffer + extensions.
6. Parse frontmatter → meta. Extract headings → outline. Scan incoming wikilinks → backlinks.

### Flow C — Edit → save (`Cmd+S`)

1. Keystrokes → CM6 updates doc.
2. Debounced (500ms idle): mark tab dirty, write draft to localStorage at `draft:{path}`.
3. `Cmd+S` → `PUT /repos/{o}/{r}/contents/{path}` with `{ message, content: base64(doc), sha: knownSha, branch }`.
4. 200/201 → replace `sha` in store, clear dirty, clear draft, toast `saved`.
5. 409 → open `<ConflictModal>` with remote content (fetched via GET); user picks side; chosen side PUT with latest SHA.
6. 401/403 → settings modal opens, drafts preserved.
7. Network fail → keep dirty, queue retry on `online` event.

### Flow D — Attachment paste

1. CM6 paste event → detect image blob.
2. Read as ArrayBuffer → base64.
3. Filename `${YYYYMMDDHHMMSS}-paste.${ext}`.
4. `PUT /contents/{attachmentFolderPath}/{filename}`.
5. On success, insert `![[{attachmentFolderPath}/{filename}]]` at cursor.
6. On fail, toast; editor not mutated.

### Flow E — Wikilink click / autocomplete

1. Type `[[` → CM6 autocomplete source reads from wikilink index → fuzzy rank titles.
2. Click rendered `[[Note]]` → resolve title → path.
3. Path found → open file (Flow B).
4. Not found → create new `.md` with title as H1, PUT, add to vault + index.

### Flow F — Backlinks

1. On file open, look up the active file in the reverse map built from wikilink index.
2. List source files with surrounding context line.
3. Render in `<BacklinksPanel>`.
4. On save, re-parse outgoing links for the saved file, update reverse map incrementally.

### Flow G — Search

1. Open `<SearchPanel>` (`Cmd+Shift+F`).
2. Ensure MiniSearch index is built. Cached in IndexedDB keyed on tree SHA. Mismatch → rebuild.
3. Query → `MiniSearch.search` → ranked snippets.
4. Click result → open file, CM6 jumps to first match offset.

## Error Handling

| Condition | Detection | User-facing | State action |
|---|---|---|---|
| Invalid PAT | `GET /user` → 401 | Onboarding shake, message about `repo` scope | Form kept, no storage |
| Lost scope mid-session | any call → 401/403 | Toast + settings modal | Drafts preserved |
| Rate limit hit | `X-RateLimit-Remaining: 0` | Banner with reset time | Queue reads, block writes |
| Save conflict | `PUT` → 409 | `<ConflictModal>` 3-way view | User picks side, PUT with latest SHA |
| Offline | `fetch` throws / `navigator.onLine=false` | Status-bar badge, saves queued | Drafts in localStorage, auto-retry on `online` event |
| Repo not found | `GET /repos` → 404 | Settings modal error | Block vault load |
| Branch protected | 422 on PUT | Toast "branch protected" | Block saves |
| File deleted upstream | PUT → 404 | Toast + recreate/discard prompt | User choice |
| Binary file opened | non-text MIME | Placeholder "binary — not editable" | No CM6 mount |
| Large file (>1 MB) | size check pre-decode | Warn, "open anyway" button | Soft limit |
| Attachment upload fail | PUT non-2xx | Toast; no editor mutation | — |
| Corrupt IndexedDB | open throws | Fall back to in-memory, toast once | Rebuild on reconnect |
| Draft restore on reload | `draft:*` key present | Prompt "restore unsaved edits to X?" | Load or discard |

**Invariant:** unsaved content is never lost to network/server failure. Only explicit user "discard" clears drafts.

## Testing Strategy

**Stack:** Vitest (unit + integration), React Testing Library (components), Playwright (e2e smoke), MSW (Mock Service Worker) for `api.github.com`.

| Layer | Tool | Scope |
|-------|------|-------|
| Unit — pure logic | Vitest | `lib/wikilinks`, `lib/markdown`, path resolvers, conflict checks |
| Unit — editor extensions | Vitest + CM6 harness | wikilink decoration, paste handler, frontmatter fold |
| Store | Vitest | Zustand slices, dirty flag transitions |
| Component | RTL + MSW | `FileExplorer`, `CommandPalette`, `ConflictModal` |
| Integration | RTL + MSW | connect → open → edit → save; conflict resolution; attachment paste |
| E2E smoke | Playwright + MSW | onboarding, open, edit, save, conflict — headless |

**Fixtures:** `tests/fixtures/vault-small/` (10 files), `tests/fixtures/vault-big/` (500 files) as deterministic JSON trees. MSW toggles rate-limit simulation.

**Coverage targets (soft):** `lib/` ≥ 90 %, components ≥ 60 %, e2e = breadth not depth.

**TDD cadence:** red → green → refactor → commit. Every task in the plan follows this cycle.

## File Structure

```
obsidian-web/
├── index.html
├── vite.config.ts
├── vercel.ts
├── tsconfig.json
├── package.json
├── .env.example
├── public/
│   └── favicon.svg
├── src/
│   ├── main.tsx
│   ├── App.tsx
│   ├── components/
│   │   ├── Shell.tsx
│   │   ├── Ribbon.tsx
│   │   ├── sidebar/
│   │   │   ├── FileExplorer.tsx
│   │   │   ├── SearchPanel.tsx
│   │   │   └── TagsPanel.tsx
│   │   ├── editor/
│   │   │   ├── EditorPane.tsx
│   │   │   ├── TabBar.tsx
│   │   │   └── MarkdownEditor.tsx
│   │   ├── right/
│   │   │   ├── BacklinksPanel.tsx
│   │   │   └── OutlinePanel.tsx
│   │   ├── modals/
│   │   │   ├── CommandPalette.tsx
│   │   │   ├── QuickSwitcher.tsx
│   │   │   ├── ConflictModal.tsx
│   │   │   └── SettingsModal.tsx
│   │   ├── OnboardingScreen.tsx
│   │   └── StatusBar.tsx
│   ├── lib/
│   │   ├── github.ts
│   │   ├── vault.ts
│   │   ├── markdown.ts
│   │   ├── wikilinks.ts
│   │   ├── search.ts
│   │   ├── attachments.ts
│   │   ├── commands.ts
│   │   ├── storage.ts
│   │   ├── rateLimit.ts
│   │   └── editor/
│   │       ├── index.ts
│   │       ├── wikilinkAutocomplete.ts
│   │       ├── wikilinkDecoration.ts
│   │       ├── livePreview.ts
│   │       ├── imageEmbed.ts
│   │       ├── pasteHandler.ts
│   │       └── frontmatterFold.ts
│   ├── store/
│   │   ├── vaultStore.ts
│   │   ├── tabsStore.ts
│   │   ├── settingsStore.ts
│   │   └── searchStore.ts
│   ├── hooks/
│   │   ├── useShortcut.ts
│   │   └── useTheme.ts
│   ├── styles/
│   │   ├── theme-dark.css
│   │   ├── theme-light.css
│   │   └── globals.css
│   └── types/
│       ├── github.ts
│       └── vault.ts
└── tests/
    ├── setup.ts
    ├── fixtures/
    │   ├── vault-small/
    │   └── vault-big/
    ├── mocks/
    │   └── githubHandlers.ts
    ├── unit/
    ├── components/
    ├── integration/
    │   └── flows/
    │       ├── connect-open-edit-save.test.tsx
    │       ├── conflict-resolve.test.tsx
    │       └── attachment-paste.test.tsx
    └── e2e/
        └── smoke.spec.ts
```

**Conventions:**

- One concept per file. Filename matches the default export.
- `lib/` is pure; `components/` is UI; `store/` is state. No cross-cutting.
- Tests mirror source path; `foo.ts` → `tests/unit/foo.test.ts`.
- CSS modules for component-scoped styles; global CSS only for themes and reset.

## Open Items (Explicitly Deferred)

- OAuth sign-in — PAT-only for MVP.
- Graph view — noted, not scoped.
- Mobile — noted, desktop-first.
- Plugin API — noted, not scoped.
- Multi-branch editing — MVP edits default branch only.
- CSS snippet injection — XSS sandboxing work, deferred.
