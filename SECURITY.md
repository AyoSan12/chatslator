# Contributing to Chatslator

Thanks for your interest in contributing! This is a small Chrome extension project and contributions of all sizes are welcome.

---

## Getting Started

1. **Fork** the repository
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/chatslator.git
   cd chatslator
   ```
3. **Load the extension** in Chrome developer mode:
   - Go to `chrome://extensions/`
   - Enable Developer Mode
   - Click "Load unpacked" → select the `chatslator-v3` folder
4. **Create a branch** for your changes:
   ```bash
   git checkout -b feat/your-feature-name
   # or
   git checkout -b fix/the-bug-youre-fixing
   ```

---

## Workflow

### Branches

| Prefix | Use case |
|---|---|
| `feat/` | New features |
| `fix/` | Bug fixes |
| `docs/` | Documentation only changes |
| `refactor/` | Code restructuring (no behavior change) |
| `chore/` | Dependency, config, or build changes |

### Commit messages

Use short, imperative-style messages:
```
feat: add support for Kick.com chat
fix: YouTube iframe not detected when chat loads late
docs: update installation steps for Chrome 124+
```

---

## Testing Checklist

Before submitting a PR, please verify:

- [ ] Extension loads without errors in `chrome://extensions/`
- [ ] Translation works on **YouTube Live** chat (main page)
- [ ] Translation works on **YouTube Live** chat (embedded iframe page)
- [ ] Translation works on **Twitch** chat
- [ ] Popup toggles (Enable, platform buttons, options) function correctly
- [ ] Stats update correctly (translated / skipped / languages)
- [ ] Settings persist after closing and reopening the popup
- [ ] No console errors in the extension's service worker (`chrome://extensions/` → "Service Worker" link)
- [ ] No console errors in the page's content script (DevTools → Console on YouTube/Twitch)

---

## Code Style

- Plain ES2020+ JavaScript — no build step, no bundler
- Use `const`/`let`, arrow functions, template literals
- Keep functions small and focused
- Add a comment above any non-obvious logic
- Follow the existing naming conventions (`camelCase` for variables/functions)

---

## Reporting Issues

- Use the [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md) template for bugs
- Use the [Feature Request](.github/ISSUE_TEMPLATE/feature_request.md) template for ideas
- Include Chrome version, OS, and the specific YouTube/Twitch URL if relevant

---

## Pull Request Guidelines

- **One feature or fix per PR** — easier to review and revert if needed
- Fill in the PR template fully
- If your PR changes the UI, include a screenshot or short screen recording
- PRs that break the testing checklist above will be asked to revise before merging

---

## Questions?

Open a [Discussion](https://github.com/yourusername/chatslator/discussions) or leave a comment on the relevant issue.
