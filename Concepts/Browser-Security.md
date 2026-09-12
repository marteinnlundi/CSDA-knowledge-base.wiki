# Browser Security

Modern browsers implement several security boundaries to limit the damage if a web page is malicious or compromised. Understanding the architecture explains why certain attacks work and how defences are structured.

---

## Browser Isolation — Sandboxing

Browser applications (including JavaScript) run in a protected **sandbox**:

- Restricted access to the local file system (requires explicit user permission).
- In theory, can only access web pages from the site that served the script.
- The operating system may provide additional isolation if the browser sandbox is breached.

**Why it matters:** a compromised script should not be able to read your files or run arbitrary OS commands. Sandbox escapes are extremely high-value vulnerabilities.

---

## Browser Architecture

A browser splits work across several components. The split matters for security because each component has a different trust level and attack surface.

### Rendering Engine vs Browser Kernel

| Rendering Engine | Browser Kernel |
|-----------------|---------------|
| HTML parsing | Cookie database |
| CSS parsing | History database |
| Image decoding | Password database |
| JavaScript interpreter | Window management |
| Regular expressions | Location bar |
| Layout & rendering | Safe Browsing blocklist |
| DOM | Network stack / SSL/TLS |
| SVG, XML, XSLT | Disk cache, Download manager |

Both share: URL parsing, Unicode parsing.

> The rendering engine handles untrusted web content. The kernel holds sensitive persistent data. Separating them limits what a malicious page can reach even if it exploits the renderer.

### Chrome's Multi-Process Model

Chrome runs each **tab as a separate process** (on Linux). The browser process (kernel) is privileged; each Renderer process runs in a sandbox. Communication happens via **IPC** (Inter-Process Communication).

- A renderer exploit cannot directly access cookies or the disk — it must escape to the browser process.
- Font parsing and other high-risk operations are done in user mode to reduce kernel attack surface.

### Microsoft Edge (AppContainer)

Edge introduced **AppContainer (AC)** isolation, with multiple containers:

| Container | Purpose |
|-----------|---------|
| Internet app container | Untrusted web content |
| Intranet app container | Intranet sites |
| Extensions app container | Browser extensions |
| Manager app container | Coordination |
| Flash app container | Adobe Flash (now retired) |

**Impact on attackers compared to Internet Explorer:**
- 100% reduction in access to MUTEXes (fewer lock-based attacks).
- 90% reduction in WinRT and DCOM API access.
- 70% reduction in events and symlinks.
- 40% reduction in device access.

---

## Rendering Engine — Per-Tab Isolation

Each browser window (tab) or frame:
- Loads content and displays it to the user.
- Responds to events.
- Can access multiple web sites from one page (e.g. ads, analytics).

Chrome runs each tab's renderer as a **sandbox process**. If the renderer is compromised, the attacker is still inside the sandbox and must chain a second exploit to escape to the OS.

---

## Spectre Side-Channel Attacks (2019)

Speculative execution attacks like **Spectre** and **Meltdown** revealed that hardware-level optimisations leak information across isolation boundaries:

> "Speculative vulnerabilities on today's hardware defeat all language-enforced confidentiality with no known comprehensive software mitigations."
> — Spectre Forward Prediction Attacks 2019

- Untrusted code can construct a **universal read gadget** to read all memory in the same address space through side-channels.
- **Chrome's response:** shifted the security model to **process isolation** — separate OS processes rather than language-level sandbox guarantees.

---

## Browser Rendering Engines — Who Uses What

| Browser | Engine | CSS prefix |
|---------|--------|-----------|
| IE | Trident | `-ms` |
| Edge (legacy) | EdgeHTML | `-ms` |
| Firefox | Gecko | `-moz` |
| Chrome (pre-2013) / Safari / Kindle | WebKit | `-webkit` |
| Opera (old) | Presto | `-o` |
| Opera (new) / Chrome | Blink (fork of WebKit) | `-webkit` |

Knowing the engine helps predict which vulnerabilities affect which browser — many CVEs are engine-specific.

---

## Topology Considerations for Attackers

Attackers think about browser architecture hierarchically:

- **Determine the control path** — which component controls which.
- **Infiltrate higher levels to attack lower ones** (e.g. compromise the kernel process to bypass the renderer sandbox).
- **Create links between lower levels to attack higher** (sandbox escape).
- **Identify and sidestep synchronisation points** (e.g. race conditions in IPC).
- **Isolate levels, divide and conquer** — exploit one component at a time.
- **Break consensus** — cause components to disagree on security state.

---

## See also

- **[Concepts/Same-Origin-Policy](Concepts/Same-Origin-Policy)** — the key cross-origin boundary
- **[Concepts/XSS](Concepts/XSS)** — attacks that run code inside the renderer sandbox
- **[Concepts/Content-Security-Policy](Concepts/Content-Security-Policy)**
- **[Concepts/Clickjacking](Concepts/Clickjacking)**
