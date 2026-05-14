# AGENTS.md

## Cursor Cloud specific instructions

### Overview

MIT App Inventor is a web-based IDE for creating Android/iOS mobile apps using visual block-based programming. The main development services are:

1. **App Engine Dev Server** (port 8888) — Main web IDE (GWT + Java servlets)
2. **Build Server** (port 9990) — Compiles user projects into APKs (optional for IDE development)

### Environment Prerequisites

- **Java 11** (OpenJDK) — must be the active JDK (`JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64`)
- **Apache Ant** 1.10+
- **Google Cloud SDK** at `/opt/google-cloud-sdk` (provides `java_dev_appserver.sh`)
- **Node.js 20+** and **Firefox** (for Blockly/Karma tests)
- **32-bit libraries**: `libc6-i386`, `lib32z1`, `lib32stdc++6` (for Android build tools)
- **PATH** must include `/opt/google-cloud-sdk/bin`

### Building

All build commands run from `/workspace/appinventor`:

```bash
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export PATH="/opt/google-cloud-sdk/bin:$PATH"

ant MakeAuthKey          # only needed once (creates ~/.appinventor/authkey.zip)
ant -Dskip.ios=true noplay   # builds App Engine server + Build Server (skip iOS on Linux)
```

### Running the Dev Server

```bash
cd /workspace/appinventor
java_dev_appserver.sh --port=8888 --address=0.0.0.0 appengine/build/war/
```

- The dev server uses local App Engine datastore (emulated, no external DB needed).
- Auth in dev mode: use Google App Engine dev login (accepts any email) or local auth.
- After first login, you must accept the Terms of Service before reaching the IDE.

### Running Tests

```bash
cd /workspace/appinventor
ant -Dskip.ios=true tests    # runs all Java + JS tests
ant BlocklyTest              # runs only Blockly/JS Karma tests (Firefox headless)
```

### Non-obvious Gotchas

- The GWT compilation (part of `ant noplay`) is the slowest step (~2-3 minutes). Incremental builds with Super Dev Mode (`ant devmode`) avoid full recompilation.
- The auth key (`ant MakeAuthKey`) persists at `~/.appinventor/authkey.zip`. It only needs to be generated once per machine; subsequent builds reuse it.
- iOS build targets are automatically skipped on Linux. Always pass `-Dskip.ios=true` to avoid iOS-related warnings.
- Git submodules (`git submodule update --init`) must be initialized before building — the Picrin Scheme submodule is required for compilation.
- `npm install` in `/workspace/appinventor` is needed for Karma/Mocha test dependencies (Blockly tests).
