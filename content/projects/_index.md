+++
# My projects. Each card links to the project's website, published from its own repository (IRust's is its
# book, in this one). A project without a website links to its Flathub page, or else to its GitHub repository.
#
# Each project site owns /<repo>/ on this domain, so no page, section or static folder of the blog may use
# a project's name at the root: not content/tandem/, static/tandem/ or a page with path = "tandem".
#
# New project: add it below, with its icon in static/projects/ and an 880x550 screenshot
# (sample data) in static/projects/screenshots/. Its tags are the systems it runs on; a library's start with
# "Library", then what it runs on.
title = "Projects"
template = "projects.html"

[[extra.projects]]
name = "Tandem"
description = "Keeps folders the same on your computers and phones, over your local network."
url = "https://sigmasd.github.io/tandem/"
icon = "projects/tandem.png"
screenshot = "projects/screenshots/tandem.webp"
tags = ["Linux", "Windows", "macOS", "Android"]

[[extra.projects]]
name = "Folder Camera"
description = "An Android camera that saves photos straight into the folders you choose."
url = "https://sigmasd.github.io/folder-camera/"
icon = "projects/folder-camera.png"
screenshot = "projects/screenshots/folder-camera.webp"
tags = ["Android"]

[[extra.projects]]
name = "Llama Chat"
description = "An Android app for your own AI models: it searches the web, drives a browser, uses the phone's tools, and writes pages it opens on your screen."
url = "https://sigmasd.github.io/llama-chat/"
icon = "projects/llama-chat.png"
screenshot = "projects/screenshots/llama-chat.webp"
tags = ["Android"]

[[extra.projects]]
name = "Inktyset"
description = "Turns handwritten pages, math first, into a typeset LaTeX or Typst document, on your own computer."
url = "https://sigmasd.github.io/inktyset/"
icon = "projects/inktyset.svg"
screenshot = "projects/screenshots/inktyset.webp"
tags = ["Linux", "Windows", "macOS"]

[[extra.projects]]
name = "Hifz"
description = "A Quran reader for memorizing, in the riwaya of Qalun, with a companion that explains and tests you: your own Claude, Codex or opencode. Windows and macOS untested."
url = "https://github.com/sigmaSd/hifz"
icon = "projects/hifz.svg"
screenshot = "projects/screenshots/hifz.webp"
tags = ["Linux", "Windows", "macOS"]

[[extra.projects]]
name = "llamatop"
description = "Runs your GGUF models with llama.cpp, shows whether they fit your graphics card, and hands them to pi and opencode at one local address. Windows and macOS untested."
url = "https://sigmasd.github.io/llamatop/"
icon = "projects/llamatop.svg"
screenshot = "projects/screenshots/llamatop.webp"
tags = ["Linux", "Windows", "macOS"]

[[extra.projects]]
name = "digest"
description = "A daily digest of Hacker News and r/LocalLLaMA, written by your own AI agent from an archive on your computer, with a chat about any day. Windows and macOS untested."
url = "https://github.com/sigmaSd/digest"
icon = "projects/digest.svg"
screenshot = "projects/screenshots/digest.webp"
tags = ["Linux", "Windows", "macOS"]

[[extra.projects]]
name = "Workflow"
description = "Watches your project's pipeline of scripts and drives it: where every item stands, what failed and why, run, retry or redo, and on a schedule. Windows and macOS untested."
url = "https://github.com/sigmaSd/workflow"
icon = "projects/workflow.svg"
screenshot = "projects/screenshots/workflow.webp"
tags = ["Linux", "Windows", "macOS"]

[[extra.projects]]
name = "Bandito"
description = "Shows how much each app downloads and uploads, and limits any of them."
url = "https://sigmasd.github.io/bandito-gtk/"
icon = "projects/bandito.svg"
screenshot = "projects/screenshots/bandito.webp"
tags = ["Linux"]

[[extra.projects]]
name = "acp-chat"
description = "An AI chat for your web app, in one HTML tag, with Claude Code, Codex or opencode behind it."
url = "https://sigmasd.github.io/acp-chat/"
icon = "projects/acp-chat.svg"
screenshot = "projects/screenshots/acp-chat.webp"
tags = ["Library", "Node.js"]

[[extra.projects]]
name = "IRust"
description = "A Rust REPL for the terminal: type Rust and see what it does. Opens its book."
url = "/irust_book/"
icon = "projects/irust.png"
screenshot = "projects/screenshots/irust.webp"
tags = ["Linux", "Windows", "macOS"]

[[extra.projects]]
name = "Stimulator"
description = "Keeps your computer awake: no automatic suspend, no screen blanking or locking."
url = "https://flathub.org/apps/io.github.sigmasd.stimulator"
icon = "projects/stimulator.svg"
screenshot = "projects/screenshots/stimulator.webp"
tags = ["Linux"]

[[extra.projects]]
name = "Share"
description = "Drop a file and anyone on your local network gets it by scanning a QR code. Receives files the same way."
url = "https://flathub.org/apps/io.github.sigmasd.share"
icon = "projects/share.svg"
screenshot = "projects/screenshots/share.webp"
tags = ["Linux"]

[[extra.projects]]
name = "Ping Monitor"
description = "Charts live ping times to several hosts at once."
url = "https://flathub.org/apps/io.github.sigmasd.pingmonitor"
icon = "projects/pingmonitor.svg"
screenshot = "projects/screenshots/pingmonitor.webp"
tags = ["Linux", "Android"]

[[extra.projects]]
name = "Record Apps"
description = "Records the sound of one app, not the whole computer."
url = "https://flathub.org/apps/io.github.sigmasd.recordapps"
icon = "projects/recordapps.svg"
screenshot = "projects/screenshots/recordapps.webp"
tags = ["Linux"]

[[extra.projects]]
name = "VirtAudio"
description = "Makes your phone a microphone for your computer, over your local network."
url = "https://flathub.org/apps/io.github.sigmasd.VirtAudio"
icon = "projects/virtaudio.svg"
screenshot = "projects/screenshots/virtaudio.webp"
tags = ["Linux"]

[[extra.projects]]
name = "ADB WiFi"
description = "Connects an Android phone to ADB over WiFi: scan a QR code, no USB cable."
url = "https://github.com/sigmaSd/adb-wifi"
icon = "projects/adb-wifi.svg"
screenshot = "projects/screenshots/adb-wifi.webp"
tags = ["Linux"]

[[extra.projects]]
name = "DG"
description = "A launcher that starts as a search bar: open apps and files, run commands, add plugins."
url = "https://github.com/sigmaSd/dg"
icon = "projects/dg.svg"
screenshot = "projects/screenshots/dg.webp"
tags = ["Linux", "Windows", "macOS"]

[[extra.projects]]
name = "Chef"
description = "Installs the programs your distribution doesn't package, keeps them up to date and runs them."
url = "https://github.com/sigmaSd/Chef"
icon = "projects/chef.svg"
screenshot = "projects/screenshots/chef.webp"
tags = ["Linux"]
+++
