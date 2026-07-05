# Vue Notes

A clean, responsive note-taking app built with **Vue 3**, **Vite**, and **Quill**. Notes are persisted in `localStorage`.

## Features

- **Rich-text editing** — full Quill toolbar (headings, bold, italic, lists, links, images, blockquotes, code blocks)
- **Dark / light mode** — toggle with ☀/☾ button, preference saved to `localStorage`, no flash on reload
- **Sidebar list** — sort by last updated, preview excerpt, one-click select, delete with hover
- **Save to localStorage** — 💾 button persists all notes; auto-saves on delete
- **Export to Markdown** — 📄 `.md` downloads the current note converted from HTML to Markdown
- **Mobile responsive** — below 768 px the resizable split pane becomes a stacked layout with a back button
- **Resizable panes** — drag the divider to resize the sidebar (desktop only)

## Stack

| Layer | Tech |
|-------|------|
| Framework | Vue 3 (Options API) |
| Build | Vite 6 |
| Package manager | npm |
| Editor | VueQuill (Quill) |
| Markdown export | Turndown |
| Split pane | vue-resizer |
| Styles | SCSS + CSS custom properties (theming) |

## Getting started

```bash
npm install
npm run dev     # http://localhost:5173
npm run build   # production build → dist/
npm run preview # preview production build
```

## Deploying on Dokploy

This project includes a multi-stage **Dockerfile** and **nginx.conf** ready for Dokploy.

### 1. Push to a Git repo

```bash
git init
git add .
git commit -m "initial"
git remote add origin <your-repo-url>
git push -u origin main
```

### 2. Create an application in Dokploy

1. Go to your Dokploy dashboard → **Create Application** (or edit existing)
2. Connect your Git provider and select the repo
3. **Critical**: set these fields:

   | Setting | Value |
   |---------|-------|
   | **Build Type** | **Dockerfile** |
   | Build Context | `/` (repo root) |
   | **Port** | **80** |

4. _Optional_ — add a custom domain

### 3. Deploy

Click **Deploy**. Dokploy will:
- Build the Docker image (Node → Vite build → Nginx)
- Run the container
- Expose port 80

### Manual Docker build

```bash
docker build -t vue-notes .
docker run -p 8080:80 vue-notes
# → http://localhost:8080
```

## Project structure

```
src/
├── App.vue                  # root: layout, theme, notes CRUD, localStorage
├── main.js                  # Vue app entry
├── style.css                # global styles, CSS variables for theming
├── types.ts                 # Note interface
└── components/
    ├── TopBar.vue           # title bar, traffic lights, Save/Export/Theme buttons
    ├── List.vue             # note sidebar: sorted list, select, new, delete
    ├── VueQuill.vue         # Quill editor wrapper with theme-aware styles
    └── Tiptap.vue           # (unused) alternative TipTap editor
```