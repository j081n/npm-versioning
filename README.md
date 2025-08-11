# 📦 npm Version Command Cheat Sheet

## I've created this markdown to document things that I often use.

Semantic Versioning format:

Example: `1.2.3`

| Command                  | Example Before → After | When to Use                                                                 |
|--------------------------|------------------------|------------------------------------------------------------------------------|
| `npm version patch`      | `1.2.3` → `1.2.4`      | Small **backwards-compatible bug fixes**. No new features.                   |
| `npm version minor`      | `1.2.3` → `1.3.0`      | **Backwards-compatible new features**. No breaking changes.                  |
| `npm version major`      | `1.2.3` → `2.0.0`      | **Breaking changes**. API/behavior changes that may require user adjustments.|
| `npm version prerelease` | `1.2.3` → `1.2.4-0`    | Pre-release/testing versions. Combine with `--preid` (e.g., `alpha`, `beta`).|
| `npm version prepatch`   | `1.2.3` → `1.2.4-0`    | Patch pre-release.                                                           |
| `npm version preminor`   | `1.2.3` → `1.3.0-0`    | Minor pre-release.                                                           |
| `npm version premajor`   | `1.2.3` → `2.0.0-0`    | Major pre-release.                                                           |

---

## 📌 What Happens When You Run `npm version ...`
- Updates the `version` field in `package.json` & `package-lock.json`.
- Creates a **Git commit** with the new version.
- Creates a **Git tag** (e.g., `v1.3.0`).

---

## 💡 Quick Memory Trick
- **PATCH** → “Fix it” 🛠 (bug fixes only)
- **MINOR** → “Add it” ✨ (new features, no breakage)
- **MAJOR** → “Break it” 💥 (breaking changes)
