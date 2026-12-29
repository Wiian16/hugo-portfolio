---
date: 2026-12-28T14:51:46-06:00
description: "A pure Rust, Linux-first version of the Deej project"
image: "/images/projects/deej-build-3d-annotated.webp"
imageAlt: "A Deej board with sliders annotated with the volumes they control"
tags: ["Rust"]
title: "Deej Rust Port"
type: "post"
draft: true
---

> This project is a work in progress and not ready for general use.

The Deej project is one that I have been using for some time now. I built my first board (not pictured above, sorry) in 2024 and haven't been able to live without it since. It's a great solution for managing volumes for gaming, watching movies, online meetings, or really anything to do with volume on a PC.

However, when I transitioned my main system to using Linux, some issues started to appear. The original Deej project it built with Windows as its primary target, and the project hasn't been updated since July 3, 2021 at the time of writing. Some issues appeared as dependencies aged and fell out of the normal repositories, meaning I would need to compile older versions of libraries like `webkitgtk`, which can take hours, even on modern platforms. There are also issues when interfacing with Linux audio systems. On PulseAudio, for example, starting a game through Proton creates and destroys so many new audio channels that Deej needs to be restarted to work properly.

For a while I dealt with these issues by adding supporting scripts to mitigate issues or by finding community forks that solved some issues I found. But I'm a software developer, and this seemed like a fun problem to dedicate some weekends to.

# The Port

The original Deej project is written in Go, a language that I am unfortunately unfamiliar with. I am familiar with Rust, however, and Rust is a language that is good at handling everything as low as reading data from a serial connection to interfacing with system audio, and the ecosystem has so many amazing libraries that it's hard to pass up.

There were a lot of systemic issues that I'd been hitting with the Go version, which I will discuss later, that also contributed to my decision of rewriting this in Rust. I decided to start with a clean slate, and implement a soft version of clean-room engineering: I did not reference the original code unless necessary, I only used my knowledge of the protocols, formats, and behaviors to create this new version.

## Goals

I had several goals that acted as guiding principles while I was designing my port.

### 1. Backwards Compatibility

I wanted this port to be compatible with everything else that the original version uses. This means that I don't need to rewrite my configs or create a new Arduino script to transmit slider values. The config file structure and Arduino code are unchanged in this port.

### 2. Cross-Platform Possibility

While this port is targeted primarily at Linux devices, all platform-specific code is kept to a minimum. At the time of writing, only serial port reading and the audio adapter would need to be converted to allow for Windows compatibility.

### 3. Asynchronous Programming

This app is designed to run at all times on a computer and may get heavily used during heavy loads such as gaming. Because of this, I committed to using `tokio` to implement asynchronous programming and keep work to a minimum. For example, the task responsible for setting app volumes only does work when sliders change, so most of the time it can sit idle.

### 4. Ease of Use

This is where some new features come in. I want this app to be as plug-and-play as possible. This means keeping some original features such as live config reloading, but also adding some. For easier debugging, there are selectable log levels with meaningful output. For better customization, a config flag has been added to allow using different configurations and keeping the config file in a different location than the binary. In the future I also plan to add a `systemd` service to make setup even easier.

# The Code

The workspace is split into three crates:

- **deej-rs:** the command-line interface (CLI), handles the CLI arguments, config reading, logging config, and manages the `tokio` async runtime
- **deej-lib:** contains the main engine, handles reading sliders, noise reduction, and orchestrating audio updates
- **pulseaudio-wrapper:** a Rusty async wrapper for the Rust bindings into the PulseAudio C library, more about this in a moment

## The Engine

As I stated above, I used a clean-room style approach to this project, which means the engine was designed from scratch. It uses an event-based design starting from the sliders.

1. When a slider frame is received (ex. `401|410|517|561|612`), we first validate it, if it doesn't contain the correct number of sliders or has extraneous characters, the event stops here.
2. After ingesting a frame, it is sent to the smoother, which is responsible for both removing noise from hardware and deciding if an update is necessary. If no sliders have changed enough to overcome noise reduction, the event stops here.
3. When an event is generated from the smoother, it's index and value is passed to the audio adapter, which then looks up what apps should be updated from the config and sends the updates to the system audio interface. This adapter system is designed to be fully interchangeable between different systems.

## PulseAudio Wrapper

The `pulseaudio-wrapper` crate in this project was very important to getting this system to work on Linux. I chose to implement a PulseAudio system first, since that allows compatibility with PulseAudio and PipeWire, two commonly used audio systems, and my chosen systems.

However, there was not a Rust library that allowed for natively changing channel volumes. The only options were either too simple for what Deej needs to do, or were just a binding to the native C PulseAudio library (the `libpulse-binding` crate). Because I needed fairly granular control over the audio system, I needed the full API provided by `libpulse-binding`.

There was a very large problem with this crate though. It uses C-style structs and callback functions for asynchronous programming. I need Rust structs that my program can own and use to manage volumes and functions that work with the async-await style of `tokio`. This is where I started writing `pulseaudio-wrapper`.

It is a wrapper that provides a struct that translates between `libpulse-binding` and a Rusty async-await style API. It manages a dedicated thread for communicating with PulseAudio, receiving callbacks from the C library and translating them into async-await style functions, and converting the received, borrowed structs from C into owned Rust versions.

This layer is what allows the PulseAudio adapter for the Deej engine to remain relatively simple and enables me to add more complex features, such as keeping a registry of open channels to avoid overwriting other audio apps' changes. Coincidentally, this elegant solution also solved issues like requiring a restart if too many channels are created and destroyed at once, such as when a Proton game is launched.

# Future Work

This project is not yet complete, and I have several features that I plan on adding.

1. Notifications: alerting the user about the board getting disconnected, a dead audio service connection, etc.
2. Packages: ready-to-use packages for major Linux distributions
3. Systemd service: auto-start for the app, removing the need for custom user startup scripts or manual activation
4. Windows support: adding support for reading Windows COM ports into the event loop and interfacing with the Windows audio system

# Links

- [Github repo](https://github.com/Wiian16/deej-rs)
- [Upstream Repo](https://github.com/omriharel/deej)
- [Image: deej build illustration by Omri Harel](https://github.com/omriharel/deej/blob/master/assets/build-3d-annotated.png) (converted to webp)
