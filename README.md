# Rollout Calendar v2-root (minimal + stable)

This is the original v2 look with only **minimal fixes** so it “just works” again.

**Fixes (only the essentials)**
- No more freeze when creating a project (we let the DB auto-generate `id`).
- Cancel buttons simply close the modal.
- Adding a task requires an active project (clear prompt), so tasks don’t disappear.

**Deploy / Use**
- Unzip and open `index.html`, or push to GitHub and import to Vercel.
- If Chrome blocks storage on `file://`, run a tiny local server: `python3 -m http.server` then open http://localhost:8000
