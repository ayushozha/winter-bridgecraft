# Bridgecraft

Keep the centers of paper letters from falling out. Type a word, check the loose pieces, add bridges and take away a print-sized SVG.

[Open Bridgecraft](https://winterlabs.srv1165436.hstgr.cloud/bridgecraft/) · [Watch the 52-second film](https://winterlabs.srv1165436.hstgr.cloud/bridgecraft/watch.html) · [Read the project notes](projects/bridgecraft/README.md)

[![Bridgecraft film poster](projects/bridgecraft/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/bridgecraft/watch.html)

Built for [Syntax Hacks 2026](https://syntax-hacks-2026.devpost.com/). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/bridgecraft/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/bridgecraft/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py bridgecraft
```

To test the hosted app and film playback, run `python test/flows.py bridgecraft --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/bridgecraft/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/2eba6f24bcf22264663f15d44e192f63d85e12bf/projects/bridgecraft/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/2eba6f24bcf22264663f15d44e192f63d85e12bf/motion/bridgecraft) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/bridgecraft.mp4) or read the [captions](projects/bridgecraft/captions.vtt). The film’s SHA-256 digest is `5010b97a88c5698586f8d62c3356e19ab1f1d07ffec5ec949ffb3b6743b41e43`.
