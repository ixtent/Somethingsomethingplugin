# ⚡ BetterDiscord → Bunny Porting Lab

<p align="center">
  <strong>Turn a desktop plugin into a clean, reviewable mobile-porting workspace — without ever running untrusted plugin code.</strong>
</p>

<p align="center">
  <img alt="Runtime: Node.js 18+" src="https://img.shields.io/badge/runtime-Node.js%2018%2B-5FA04E?logo=node.js&amp;logoColor=white">
  <img alt="Dependencies: zero" src="https://img.shields.io/badge/dependencies-zero-6e56cf">
  <img alt="Input code: never executed" src="https://img.shields.io/badge/input%20code-never%20executed-2da44e">
  <img alt="Interface: browser GUI + CLI" src="https://img.shields.io/badge/interface-GUI%20%2B%20CLI-218bff">
</p>

> [!IMPORTANT]
> This is a **porting assistant**, not a one-click compatibility layer. BetterDiscord plugins target Discord Desktop’s Electron/DOM environment; Bunny-family plugins target a React Native/Vendetta-style mobile runtime. This tool makes the work visible, organized, and safer — then you port the compatible features deliberately.

This zero-dependency Node.js script turns a BetterDiscord `.plugin.js` file into a reviewable Bunny/Vendetta-style package scaffold. It does **not** execute the input plugin.

```powershell
node .\convert-bd-to-bunny.mjs C:\path\to\MyPlugin.plugin.js --out C:\path\to\my-bunny-port --emit-rewrite
```

It produces:

- `manifest.json` — Bunny/Vendetta plugin metadata
- `index.js` — safe `onLoad` / `onUnload` lifecycle scaffold
- `original-betterdiscord.plugin.js` — unchanged source reference
- `PORTING_REPORT.md` — detected desktop-only APIs and porting guidance
- `heuristic-rewrite.reference.js` — optional, non-executable review copy with only a few text substitutions

Run a built-in check before use:

```powershell
node .\convert-bd-to-bunny.mjs --self-test
```

## Browser GUI

Double-click `start-gui.cmd`, or run this from the `bd-to-bunny` folder:

```powershell
node .\bd-to-bunny-gui.mjs
```

It opens a local page at `http://127.0.0.1:39177`. If that port is busy, it automatically tries the next available local port and prints the address in the terminal. Choose the `.plugin.js` file, set an output folder, and click **Create Bunny scaffold**. The interface sends the source only to the local helper on your computer; it does not upload or execute the plugin. Press **Stop GUI** or `Ctrl+C` in the terminal when finished.

## Why it cannot be a one-click conversion

BetterDiscord plugins run in Discord Desktop's Electron/DOM environment. Bunny-family plugins target the mobile React Native runtime and use Vendetta-style APIs such as `vendetta.metro`, `vendetta.patcher`, `vendetta.ui`, and `vendetta.storage`. Desktop module names, DOM manipulation, CSS injection, Node/Electron calls, and settings panels must be manually redesigned or removed.

The upstream Bunny project was archived in May 2025. Use the generated manifest only with the Bunny-family client/fork you have tested, and verify compatibility with your current Discord mobile build.

---

## ✨ The porting pipeline

```text
BetterDiscord .plugin.js
          │
          ├──► metadata extraction ──────────────► manifest.json
          ├──► mobile lifecycle scaffold ─────────► index.js
          ├──► compatibility scan ────────────────► PORTING_REPORT.md
          ├──► unchanged source snapshot ─────────► original-betterdiscord.plugin.js
          └──► optional text-only rewrite hints ──► heuristic-rewrite.reference.js
```

| Superpower | What it does |
| --- | --- |
| 🔒 **Safe by default** | Reads the input as text; it never evaluates or loads the selected plugin. |
| 🧭 **Mobile reality check** | Flags `BdApi`, DOM, Electron, CSS, desktop Webpack, ZeresPluginLibrary, and settings-panel patterns. |
| 🏗️ **Bunny-ready structure** | Produces a `manifest.json` and an `onLoad` / `onUnload` entry scaffold. |
| 🧹 **Patch cleanup built in** | Generated code tracks unpatch functions so your mobile port can unload safely. |
| 🖱️ **No-terminal mode** | Includes a localhost GUI with a file picker, output-folder control, and clear results. |
| 🧪 **No dependencies** | Just Node.js — no `npm install`, no build step, no framework. |

---

## 📦 What lands in the output folder

```text
my-plugin/
├── manifest.json                         # Bunny/Vendetta plugin metadata
├── index.js                              # Your mobile entry point: onLoad / onUnload
├── PORTING_REPORT.md                     # Matches, risks, and a porting sequence
├── original-betterdiscord.plugin.js      # Untouched source reference
└── heuristic-rewrite.reference.js        # Optional: review-only substitutions
```

### The files that matter

| File | Your next move |
| --- | --- |
| `manifest.json` | Check the name, description, authors, and entry point. |
| `index.js` | Build the actual mobile port here — one feature at a time. |
| `PORTING_REPORT.md` | Start here; it explains what will not transfer directly. |
| `original-betterdiscord.plugin.js` | Keep it open as an untouched behavioral reference. |
| `heuristic-rewrite.reference.js` | Optional clues only. Never make it your plugin entry point. |

---

## 🧠 Translation map

| BetterDiscord concept | Porting outcome |
| --- | --- |
| Header metadata | ✅ Extracted into a Bunny/Vendetta manifest |
| `onStart` / `onStop` intent | ✅ Given a mobile `onLoad` / `onUnload` scaffold |
| Toasts, storage, patches, module lookups | ⚠️ Reference substitutions are provided; verify every call against your mobile runtime |
| Desktop Webpack modules | ⚠️ Re-discover them on your specific Discord Mobile build |
| `document`, `window`, HTML, CSS | 🔨 Rebuild as React Native-compatible UI or omit |
| Electron / Node APIs | 🚫 Not available in the mobile plugin runtime |
| ZeresPluginLibrary | 🚫 Desktop-only; replace the needed behavior manually |
| BetterDiscord settings panels | 🔨 Rebuild for the mobile settings experience |

> [!TIP]
> A good port is incremental: make one mobile feature work, test it, clean it up correctly, then move to the next. Copying a whole desktop plugin into `index.js` is almost guaranteed to fail.

---

## 🛠️ The practical porting playbook

1. **Read the report.** Start with the smallest feature that does not need DOM, Electron, or desktop-only libraries.
2. **Find the mobile surface.** Use `vendetta.metro.findByProps()` or `findByName()` to locate the equivalent module on your target build.
3. **Patch narrowly.** Keep each patch independent, guarded, and easy to remove.
4. **Track cleanup.** Pass each unpatch function through `trackUnpatch()`.
5. **Rebuild UI natively.** Replace HTML/CSS concepts with React Native-compatible components and styles.
6. **Test the exact client.** Bunny-family forks and Discord Mobile internals can vary substantially by version.
7. **Host and install.** Serve the finished package from static hosting, then add its `manifest.json` URL in your compatible mobile client.

The generated entry point already gives you a safe lifecycle shape:

```js
export default {
  onLoad() {
    // Locate a mobile module, add a narrowly scoped patch, keep its cleanup.
  },
  onUnload() {
    // All tracked patches are removed here.
  },
};
```

---

## 🔐 Privacy & safety model

- The converter and GUI **never execute** selected plugin code.
- The GUI reads the selected file in your browser and sends its text only to its localhost helper.
- The GUI binds to `127.0.0.1`, not your LAN address.
- Generated source copies make review possible before you add any mobile code.
- The tool refuses filesystem-root output folders and does not overwrite an existing destination unless you explicitly choose `--force` / **Overwrite**.

Still audit any third-party plugin before using it. The source can contain unsafe behavior even if this converter never executes it.

---

## 🧪 Verify the tools

```bash
node ./convert-bd-to-bunny.mjs --self-test
node --check ./convert-bd-to-bunny.mjs
node --check ./bd-to-bunny-gui.mjs
```

Expected result:

```text
Self-test passed.
```

---

## 🤝 Contributing

Contributions that make this project better:

- More static compatibility detectors
- Better report messages for specific BetterDiscord libraries
- Safe, opt-in rewrite rules with tests
- Bunny-family API adapters that are documented and version-scoped
- GUI accessibility and workflow improvements

Please keep the core promise intact: **an input plugin is data, never code to execute.**

---

<p align="center">
  Built for deliberate ports, clean diffs, and fewer “why did my mobile Discord just crash?” moments. ✨
</p>
