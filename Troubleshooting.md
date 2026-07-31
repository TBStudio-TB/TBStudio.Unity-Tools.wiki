# Troubleshooting & FAQ

Common errors, edge cases, and frequently asked questions for **[Package Name]**.

---

## 🔍 Quick Diagnostics

Before diving into specific issues, run through this quick checklist:

1. **Check Assembly References:** Ensure your project's `.asmdef` files reference `TBStudio.Tools`.
2. **Unity Version:** Verify you are running Unity **[Minimum Version, e.g., 2021.3 LTS]** or newer.
3. **Console Log Level:** Enable verbose debugging by checking **[Package Setting Name] > Enable Debug Logs** in project settings.

---

### 1. Assets / Assemblies Not Found After Package Update
* **Symptom:** C# compiler throws `The type or namespace name 'X' could not be found`.
* **Cause:** Unity package cache conflict or broken assembly references.
* **Solution:**
  1. Close Unity.
  2. Delete the `Library/ScriptAssemblies/` folder in your Unity project directory.
  3. Reopen Unity to force a clean domain reload and recompile.

---


## ❓ Frequently Asked Questions (FAQ)

#### Q: Is this package compatible with the Universal Render Pipeline (URP) / HDRP?
> **A:** No, all shaders and UI components are built to support URP. (HDRP is not tested)

#### Q: Does this package allocate garbage in `Update()` loops?
> **A:** No. All runtime allocations are pooled or pre-allocated during initialization to prevent GC spikes.

---

## 💬 Getting Further Help

If your issue isn't covered here:

* **Search Issues:** Check closed issues on [GitHub Issues](https://github.com/your-username/your-repo/issues?q=is%3Aissue).
* **Open a Ticket:** Create a new issue including:
  * Unity version + OS
  * Complete console error stack trace
  * Minimal reproduction steps