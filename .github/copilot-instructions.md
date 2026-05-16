<!-- Use this file to provide workspace-specific custom instructions to Copilot. For more details, visit https://code.visualstudio.com/docs/copilot/copilot-customization#_use-a-githubcopilotinstructionsmd-file -->

# Vue 3 + Vite Project

See [README.md](../README.md) for setup and usage instructions.

## Commands

| Task | Command |
|------|---------|
| Dev server | `npm run dev` → http://localhost:5173 |
| Production build | `npm run build` → `dist/` |
| Preview build | `npm run preview` |

## Project Conventions

- **Always use Composition API with `<script setup>`** — do not use Options API
- **Single-File Components (SFCs)**: All components live in `src/components/` with `.vue` extension
- **No router or state management** is installed — add Vue Router or Pinia only when explicitly needed
- **No TypeScript** — project uses plain JavaScript; do not introduce `.ts` files without asking
- **Scoped styles**: Use `<style scoped>` in components to avoid style leakage

## Key Files

| File | Purpose |
|------|---------|
| `src/main.js` | App entry point — mounts `App.vue` |
| `src/App.vue` | Root component |
| `src/components/` | Reusable components |
| `vite.config.js` | Vite configuration (`@vitejs/plugin-vue`) |
| `index.html` | HTML entry point for Vite |

## Component Template

```vue
<script setup>
// imports and composables here
</script>

<template>
  <!-- template here -->
</template>

<style scoped>
/* styles here */
</style>
```
