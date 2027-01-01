<p align="center">
  <img src="icon.png" alt="SD-WebUI-Forge-Neo-Unraid logo: the words FORGE neo in a glowing blue-to-pink gradient on a dark circuit pattern" width="160">
</p>

# SD-WebUI-Forge-Neo-Unraid

**[Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo) by Haoming02, packaged for Unraid by Aegisnir.**

[![Blue badge with Docker logo indicating container image hosted on GitHub Container Registry, clickable to view packages](https://img.shields.io/badge/image-ghcr.io-blue?logo=docker)](https://github.com/aegisnir/sd-webui-forge-neo-unraid/pkgs/container/sd-webui-forge-neo-unraid)
[![Orange badge identifying upstream source as Forge Neo, clickable to view repository](https://img.shields.io/badge/upstream-Forge%20Neo-orange)](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo)
[![Green badge indicating AGPL-3.0 License, clickable to view license file](https://img.shields.io/badge/license-AGPL--3.0-green)](LICENSE)
[![Badge showing the latest release version, read live from GitHub, clickable to view releases page](https://img.shields.io/github/v/release/aegisnir/sd-webui-forge-neo-unraid?label=release&color=brightgreen)](https://github.com/aegisnir/sd-webui-forge-neo-unraid/releases)
[![Orange badge with Unraid logo indicating platform compatibility, clickable to visit Unraid website](https://img.shields.io/badge/platform-Unraid-F15A2C?logo=unraid&logoColor=white)](https://unraid.net/)
[![Green badge with NVIDIA logo indicating GPU support functionality, clickable to view CUDA toolkit documentation](https://img.shields.io/badge/GPU-NVIDIA-76B900?logo=nvidia&logoColor=white)](https://developer.nvidia.com/cuda-toolkit)
[![Green badge with NVIDIA logo displaying CUDA version 13.0.2 requirement, clickable to view CUDA toolkit archive](https://img.shields.io/badge/CUDA-13.0.2-76B900?logo=nvidia&logoColor=white)](https://developer.nvidia.com/cuda-toolkit-archive)
[![Badge showing Continuous Integration workflow status passing, clickable to view CI actions page](https://github.com/aegisnir/sd-webui-forge-neo-unraid/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aegisnir/sd-webui-forge-neo-unraid/actions/workflows/ci.yml)
[![Light blue badge indicating security hardening with best practices implemented, clickable to view security details](https://img.shields.io/badge/security-hardened-informational)](SECURITY.md)

Forge Neo is Haoming02's work, a maintained fork of the Stable Diffusion WebUI. This repository does not change the WebUI. It only packages it as a hardened Unraid container with NVIDIA GPU support in mind. Bugs in the WebUI itself belong [upstream](https://github.com/Haoming02/sd-webui-forge-classic/issues). Problems with the container go in the [Unraid forum support thread](https://forums.unraid.net/topic/201112-support-aegisnir-sd-webui-forge-neo-unraid/) or this repository's [issues](https://github.com/aegisnir/sd-webui-forge-neo-unraid/issues). The goal is to keep it practical, easy to use, and security-conscious.

Forge Neo's own repository includes a basic [Docker setup](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo/docker). This project is a separate, Unraid-focused packaging with its own hardening, HTTPS and login handling.

I couldn't find a Forge Neo container built for Unraid, so I made one. I had been running Forge Neo from a generic Docker image I found online, but since it wasn't built for Unraid, I ran into issues with automatic updates and other quirks. I'm making this repo public in the hopes that it will be useful to others.

> [!NOTE]
> This project started as an AUTOMATIC1111 container. AUTOMATIC1111 stopped receiving updates in March 2026 and has unpatched security issues, so it was rebased on Forge Neo. If you are coming from the old A1111 image, see [Migration Notes](#migration-notes).

This is a personal hobby project and it is heavily AI-assisted. This is also a learning experience for me which I am sharing with all of you. I care a lot about security and I am trying to make thoughtful choices, but I am not a programmer or security expert, so mistakes and inaccuracies are likely. If you notice something I could do better, please let me know. I welcome constructive criticism and feedback, and I am willing to learn and correct my mistakes. Thank you for your interest and I hope you find this useful.

> [!WARNING]
> **This container ships software with known, unfixed vulnerabilities**, mainly in Gradio, the web framework Forge Neo is built on. They are all listed in [Known security issues](#known-security-issues), with what this container does about them. Please read that section before you install.

> [!CAUTION]
> Public internet exposure is **not** the intended use case.
> If you expose this beyond a trusted network, the risk profile changes significantly and you should make those decisions carefully for your own environment.

## Built for my setup

I built this container for my own Unraid server and the way I use it, then shared it. Some defaults reflect **my** preferences rather than the most locked-down option. Each one is marked **Maintainer's choice** where it is described, with the trade-off and how to change it. In short:

| Default | Why I chose it | The trade-off | How to change it |
|---|---|---|---|
| Installing extensions from the WebUI is **on** | I install extensions from the WebUI | Anyone who can log in can run code in the container | Set **Install extensions from the WebUI** to `false` ([details](#extension-management-is-on-by-default)) |
| **CUDA malloc** is on | Forge Neo's own log recommends it on RTX cards | Rarely, memory errors on some setups | Set **CUDA malloc** to `false` ([details](#launch-options)) |
| Extensions **update themselves on every start** | I want extensions kept current without clicking through the Extensions tab | New extension code runs without review, and an update can break an extension or slow startup | Set **Update extensions on start** to `false` ([details](#launch-options)) |
| Gradio **4.44.1** instead of Forge Neo's 4.40.0 | Fixes 5 known vulnerabilities | Not tested by Forge Neo; parts of the UI may break | [Build with Gradio 4.40.0](#build-with-the-original-gradio-4400) |
| Newer **GitPython, diffusers and setuptools** than Forge Neo pins | Fixes 10 high-rated vulnerabilities | Not tested by Forge Neo; may break | Build with `--build-arg GITPYTHON_VERSION=3.1.62` (and `DIFFUSERS_VERSION`, `SETUPTOOLS_VERSION`), the same way as [the Gradio build](#build-with-the-original-gradio-4400) |
| A random login is created on first start and shown once in the container log | The WebUI is never without a login, and there is no shared default password | The password stays in the log until the container is recreated | Change the password in the auth file ([details](#authentication-defaults)) |
| HTTPS with a **self-signed** certificate | Encryption on my network without extra setup | Your browser warns once | Use your own certificate, or `WEBUI_TLS=off` ([details](#https--tls)) |
| Login lockout after **5** failed attempts for **15** minutes | Slows down password guessing | Typos can lock you out for a while | `WEBUI_LOGIN_MAX_ATTEMPTS`, `WEBUI_LOGIN_LOCKOUT_MINUTES` ([details](#login-protection)) |
| Files in `/data` readable from the host (no strict `UMASK`) | I manage models and images over SMB | Other users and apps on the server can read them | Set `UMASK=0027` ([details](#storage-and-permissions)) |
| The WebUI restarts itself when it exits | No manual restarts after crashes or "Apply and restart UI" | A crash loop keeps retrying (with growing delays) | `RESTART_ON_EXIT=0` ([details](#automatic-restart)) |
| Old settings from another WebUI are backed up and replaced automatically | Upgrades just work | You redo your settings once | Restore from the `*.pre-neo-*.bak` files ([details](#if-something-goes-wrong)) |
| Data folder `/mnt/user/ai/data` in the template | Keeps large files out of appdata | None, if you have an `ai` share | Change the **Data Directory** path in the template |

---

## Table of Contents

- [Built for my setup](#built-for-my-setup)
- [Known security issues](#known-security-issues)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [First Launch: What to Expect](#first-launch-what-to-expect)
- [Getting Your First Model](#getting-your-first-model)
- [Directory Layout](#directory-layout)
- [Configuration](#configuration)
  - [Authentication](#authentication-defaults)
  - [Login protection](#login-protection)
  - [Launch options](#launch-options)
  - [COMMANDLINE_ARGS (Extra Launch Flags)](#commandline_args)
  - [HTTPS / TLS](#https--tls)
  - [Data Directory](#--data-dir)
- [Storage and Permissions](#storage-and-permissions)
- [Security Hardening](#security-hardening-defaults)
- [Operational Notes](#operational-notes)
- [Troubleshooting](#troubleshooting)
- [Migration Notes](#migration-notes)
  - [A1111, Forge and Forge Neo: what changed](#a1111-forge-and-forge-neo-what-changed)
- [Advanced Topics](#advanced-topics)
- [Quick Reference](#quick-reference)
- [Licensing and Third-Party Notices](#licensing-and-third-party-notices)

---

## Known security issues

I want to be upfront about this: the WebUI in this container depends on software with known vulnerabilities that I cannot fully fix. Everything I know of is listed here. The newest check was on 2027-01-01.

### The main problem: Forge Neo is built on Gradio 4

Forge Neo 2.31 pins **Gradio 4.40.0**, the web framework that draws the whole UI. Gradio 4.40.0 has **28 published vulnerabilities**, including one rated critical. Gradio fixed most of them only in versions 5 and 6, and Forge Neo's UI code does not work with those. Some have no fix in any version. This is an upstream limitation: it also affects every other way of running Forge Neo, not just this container.

### What this container does about it

- **Mitigation attempt (may break things, maintainer's choice):** this image upgrades Gradio from 4.40.0 to **4.44.1**, the last Gradio 4 release. That fixes 5 of the 28 ([CVE-2024-47084](https://osv.dev/vulnerability/CVE-2024-47084), a high-rated CORS bypass, plus [CVE-2024-47166](https://osv.dev/vulnerability/CVE-2024-47166), [CVE-2024-47168](https://osv.dev/vulnerability/CVE-2024-47168), [CVE-2024-47869](https://osv.dev/vulnerability/CVE-2024-47869) and [CVE-2024-48052](https://osv.dev/vulnerability/CVE-2024-48052)). Forge Neo itself is not tested with 4.44.1, so parts of the UI might misbehave.

  **What already broke, and the patch for it (tested on 2026-10-29):** 4.44.1 serves every file type it doesn't consider safe as a *download* instead of a page resource. Its safe list is images, audio, video, plain text and JSON. That includes Forge Neo's own stylesheets and scripts, so the UI loaded half-built. This image patches Gradio during the build to add **CSS and JavaScript** to that list, and nothing else. HTML and SVG files, the types that can actually run a script when opened, are still served as downloads, so the protection that matters stays in place. A `.css` or `.js` file opened on its own only displays as text; it runs only when a page includes it. This is my patch, not Gradio's or Forge Neo's. If you hit another problem, please [open an issue](https://github.com/aegisnir/sd-webui-forge-neo-unraid/issues). You can also [build your own image with Gradio 4.40.0](#build-with-the-original-gradio-4400).
- **Login is always on**, and it is managed by the container (see [Authentication](#authentication-defaults)).
- **HTTPS is on by default**, so your password and images are encrypted as they cross your network. This is this container's own feature, not part of Forge Neo. On first start the container creates its own certificate (a *self-signed* certificate: one it vouches for itself, rather than a public authority). Your browser warns about it once; you can confirm it is genuine by comparing a fingerprint from the log. You can also supply your own certificate. See [HTTPS / TLS](#https--tls).
- **The container runs with a read-only filesystem, no root, and dropped privileges** (see [Security Hardening](#security-hardening-defaults)).
- **Installing extensions from the WebUI is ON by default**, for convenience. Anyone who can log in can install an extension, and extensions run their own code inside the container. See [Extensions](#extension-management-is-on-by-default) for how to turn it off.
- **The build still scans every image** with Trivy and refuses to publish on new high or critical findings. The Gradio vulnerabilities below are accepted one by one in [`.trivyignore`](.trivyignore), each with its reason. Every entry expires on 2027-01-31, which forces a fresh review. The scan only stops on issues that have a fix available; known issues without one are listed [further down](#other-packages-flagged-by-the-image-scan).

### Remaining Gradio 4.44.1 vulnerabilities

**How to read this table.** "Severity" is the official rating, which assumes the worst case: an app open to the whole internet. Your real risk depends on who can reach the WebUI. Keeping it on a private home network (LAN) and off the internet **lowers** the risk of most of these a lot, because an attacker first has to get onto your network. It never makes the risk zero: a compromised device, a guest on your Wi-Fi, or a malicious web page open in your own browser can still reach the WebUI.

"Does it affect this container?" was checked against the Forge Neo 2.31 source code (for example, whether Forge Neo uses the affected Gradio feature at all). Extensions can add Gradio features, so an extension can bring a "No" back into play. "Fixed in" is the first Gradio version with the fix; "none" means there is no fix yet.

| Severity | ID | What it means | Does it affect this container? | Fixed in |
|---|---|---|---|---|
| Critical | [CVE-2025-23042](https://osv.dev/vulnerability/CVE-2025-23042) | Gradio keeps a list of files the WebUI must never serve. On systems where file names ignore upper/lower case, changing the case of a name slips past that list. | **Unlikely.** The container runs Linux, where file names are case-sensitive, so the trick does not work on the container's own files. | 5.6.0 |
| High | [CVE-2024-10569](https://osv.dev/vulnerability/CVE-2024-10569) | Uploading a "zip bomb" (a tiny file that expands enormously) into a table input can crash the server. | **Not in Forge Neo itself**: it has no table input. An extension could add one. A crash would be restarted automatically. | none |
| High | [CVE-2024-10624](https://osv.dev/vulnerability/CVE-2024-10624) | Typing a specially crafted date or time can make the server's CPU spin for a long time. | **No.** Forge Neo has no date/time input. | none |
| High | [CVE-2024-10648](https://osv.dev/vulnerability/CVE-2024-10648) | A trick in the audio component can empty out a file the server can write to. | **Very unlikely.** Forge Neo only uses audio to play a finished-sound, which users cannot send anything to. | none |
| High | [CVE-2024-47867](https://osv.dev/vulnerability/CVE-2024-47867) | The helper Gradio downloads for public share links is not checked for tampering. | **Not by default.** Only matters if you add `--share`. Don't. | 5.0.0 |
| High | [CVE-2024-47870](https://osv.dev/vulnerability/CVE-2024-47870) | A timing trick can make the WebUI page send your traffic, including your login session, to an attacker's server. | **Yes, possibly.** Someone must be able to reach the WebUI. On a private LAN that means a device or person already on your network; on the internet, anyone. | 5.0.0 |
| High | [CVE-2024-47871](https://osv.dev/vulnerability/CVE-2024-47871) | Public share links use an unencrypted connection, so uploads can be read or changed in transit. | **Not by default.** Only with `--share`. | 5.0.0 |
| High | [CVE-2024-8966](https://osv.dev/vulnerability/CVE-2024-8966) | An upload with an absurdly long internal separator keeps the server busy and unreachable. | **Yes.** Forge Neo accepts uploads. Effect: the WebUI stops responding until the request ends. No data is exposed. Anyone who can reach the WebUI could try it, so exposure to the internet raises this a lot. | none |
| High | [CVE-2026-28414](https://osv.dev/vulnerability/CVE-2026-28414) | On Windows with Python 3.13+, an attacker can read any file. | **No.** Windows only; this container is Linux. | 6.7.0 |
| High | [CVE-2026-28416](https://osv.dev/vulnerability/CVE-2026-28416) | Apps that load another Gradio app from Hugging Face can be tricked into making web requests for an attacker. | **No.** Forge Neo does not load remote Gradio apps. | 6.6.0 |
| High | [CVE-2026-48545](https://osv.dev/vulnerability/CVE-2026-48545) | Apps that proxy Hugging Face Spaces can have cookies injected across users. | **No.** Same reason: no remote Spaces are loaded. | 6.15.0 |
| High | [CVE-2026-49119](https://osv.dev/vulnerability/CVE-2026-49119) | The file-browser component can be tricked into reading files outside its folder. | **No.** Forge Neo does not use that component. | 6.16.0 |
| Moderate | [CVE-2024-12217](https://osv.dev/vulnerability/CVE-2024-12217) | On Windows, a special file-name syntax slips past the blocked-files list. | **No.** Windows only. | none |
| Moderate | [CVE-2024-47164](https://osv.dev/vulnerability/CVE-2024-47164) | A check that a file is inside an allowed folder can be fooled with `..` paths, which could expose files. | **Possibly.** It could expose files the container can read, such as settings. Your models and images are already visible to anyone logged in. | 5.0.0 |
| Moderate | [CVE-2024-47165](https://osv.dev/vulnerability/CVE-2024-47165) | When the WebUI is opened as `localhost`, a hostile web page in your browser can send requests to it. | **Mostly no.** On Unraid you open it by IP or hostname, not `localhost`. Being on your LAN does not protect against this one, because the request comes from your own browser. | 5.0.0 |
| Moderate | [CVE-2024-47167](https://osv.dev/vulnerability/CVE-2024-47167) | The server can be made to fetch any web address, letting an attacker probe other devices on your network through it. | **Possibly**, for someone who can reach the WebUI. Worth knowing because the WebUI sits inside your network. | 5.0.0 |
| Moderate | [CVE-2024-47868](https://osv.dev/vulnerability/CVE-2024-47868) | Several components can be made to hand back files they should not. | **Possibly.** Same kind of exposure as CVE-2024-47164. | 5.0.0 |
| Moderate | [CVE-2024-47872](https://osv.dev/vulnerability/CVE-2024-47872) | A logged-in user can upload an HTML or SVG file with script in it; whoever opens it runs that script in their browser. | **Only matters with several users.** If you are the only one who logs in, there is nobody to target. | 5.0.0 |
| Moderate | [CVE-2025-48889](https://osv.dev/vulnerability/CVE-2025-48889) | Gradio's "flagging" feature can be made to copy files and fill the disk. | **No.** Forge Neo does not use flagging. | 5.31.0 |
| Moderate | [CVE-2026-28415](https://osv.dev/vulnerability/CVE-2026-28415) | An open redirect in Gradio's Hugging Face login flow. | **No.** That login flow is not used; this container uses its own password login. | 6.6.0 |
| Low | [CVE-2026-10783](https://osv.dev/vulnerability/CVE-2026-10783) | A weak checksum in the audio cache. | **No practical effect** here. | 6.15.1 |
| Low | [CVE-2026-27167](https://osv.dev/vulnerability/CVE-2026-27167) | With Hugging Face login buttons outside Hugging Face, the server's own Hugging Face token can leak. | **No.** No such login button is used, and the container has no Hugging Face token unless you add one. | 6.6.0 |
| Low | [GHSA-26jh-r8g2-6fpr](https://osv.dev/vulnerability/GHSA-26jh-r8g2-6fpr) | Drop-down menus accept values that are not in the list if someone sends a hand-made request. | **Yes, minor.** At worst, a setting gets an unexpected value. | 5.0.0 |

Source: [OSV](https://osv.dev/list?ecosystem=PyPI&q=gradio), package `gradio`, version 4.44.1. Plain-English summaries are mine; follow each link for the official description.

### Other packages flagged by the image scan

The build scans the finished image with [Trivy](https://trivy.dev/). Besides Gradio, its first scan found 21 high-rated issues in Python packages that Forge Neo pins. None were critical, and the operating system layer had none.

**Fixed in this image (10)** by upgrading past Forge Neo's pinned versions. This is a mitigation attempt (maintainer's choice) that Forge Neo does not test, so it may break things:

| Package | Forge Neo pins | This image | What it fixes, in plain English |
|---|---|---|---|
| GitPython | 3.1.62 | 3.2.1 | 5 issues, including running code or reading files through a malicious git repository. This matters here because the WebUI installs extensions from git repositories, and extension installs are on by default. |
| setuptools | 78.1.0 | 81.0.0 | 3 issues (in setuptools and two helpers it bundles) that only matter while packages are being installed. 81.0.0 is the newest release that still includes `pkg_resources`, which a Forge Neo built-in preprocessor needs. |
| diffusers | 0.37.1 | 0.38.0 | 2 issues where a downloaded model could run its own code even when that is supposed to be blocked. |

**Accepted (12)** because the fix needs a major new version that Forge Neo does not support, or because no fixed release exists yet:

| Package | ID | What it means | Does it affect this container? |
|---|---|---|---|
| transformers 4.57.6 | [CVE-2026-4372](https://osv.dev/vulnerability/CVE-2026-4372), [CVE-2026-5241](https://osv.dev/vulnerability/CVE-2026-5241) | Loading a model from Hugging Face that ships its own code could run that code, even with the safety switch off. Fixed only in transformers 5.x. | **Low.** Forge Neo loads model files you put in `/data`; it does not normally download models with custom code. Only add models from sources you trust. |
| transformers 4.57.6 | [CVE-2026-9856](https://osv.dev/vulnerability/CVE-2026-9856) | Saving a model with a crafted template name can write files outside the intended folder. | **Low.** Forge Neo does not save models through this function in normal use. |
| transformers 4.57.6 | [CVE-2026-145808](https://osv.dev/vulnerability/CVE-2026-145808) | The optional `transformers serve` model server can be made to load any model. That can use up memory or, if remote code is allowed, run that model's code. Fixed only in transformers 5.25.0. Published in December 2026, after the first scan. | **Not by default.** Neither Forge Neo nor this container starts that server, and it refuses to start without the `openai` package, which is not in the image. An extension could change that. |
| protobuf 4.25.9 | [CVE-2026-0994](https://osv.dev/vulnerability/CVE-2026-0994) | A crafted data file can crash the reader with deep nesting. Fixed only in protobuf 5.x/6.x. | **Low.** Only when a crafted file is loaded, for example through an untrusted model or extension. A crash is restarted automatically. |
| starlette 0.50.0 | [CVE-2026-48818](https://osv.dev/vulnerability/CVE-2026-48818) | On Windows, a crafted path can make the server reach out to another machine. | **No.** Windows only. |
| starlette 0.50.0 | [CVE-2026-54283](https://osv.dev/vulnerability/CVE-2026-54283) | Size limits are skipped for one kind of form, so a huge form can tie up memory. Fixed only in starlette 1.x, which needs a newer FastAPI than Forge Neo and Gradio 4 support. | **Yes, possibly.** The login form is that kind of form, so someone who can reach the WebUI could try it before logging in. A DoS, not a break-in. Keeping it off the internet lowers this a lot. |
| msgpack 1.1.2, urllib3 2.7.0, setuptools 70.3.0 (bundled inside pip) | [CVE-2026-114613](https://osv.dev/vulnerability/CVE-2026-114613), [GHSA-6v7p-g79w-8964](https://osv.dev/vulnerability/GHSA-6v7p-g79w-8964), [CVE-2026-97687](https://osv.dev/vulnerability/CVE-2026-97687), [CVE-2026-97689](https://osv.dev/vulnerability/CVE-2026-97689), [CVE-2025-47273](https://osv.dev/vulnerability/CVE-2025-47273) | Memory and crash issues, a proxy setting override, and a path issue in old copies that pip carries inside itself. pip 26.2.2 is the newest pip, so there is no update yet. | **Low.** These copies only run while pip installs packages for an extension. The WebUI's own urllib3 and setuptools are already the fixed versions (the build checks this). |

Each accepted item is listed in [`.trivyignore`](.trivyignore) with its reason and the same 2027-01-31 expiry.

**Not caught by the scan (4).** The build only stops on issues that have a fixed release to upgrade to. These four are rated high or critical and have no fixed release that this image can use, so the scan passes over them. They are not in `.trivyignore`; they are listed here so you know about them. Found on 2027-01-01 by checking every Python package in the image against [OSV](https://osv.dev/).

| Package | ID | Severity | What it means | Does it affect this container? |
|---|---|---|---|---|
| orjson 3.13.0 | [CVE-2026-120506](https://osv.dev/vulnerability/CVE-2026-120506), [CVE-2026-111186](https://osv.dev/vulnerability/CVE-2026-111186) | Critical, High | orjson turns data into JSON text. With specially shaped lists it can write past the end of its memory buffer. That can crash the WebUI, leak data from an earlier request, or in the worst case run code. 3.13.0 is the newest orjson, so there is no update yet. | **Possibly.** Gradio uses orjson to send most of its responses to the browser, and almost all of those need a login first. I have not tested whether an attack works here. Keep the WebUI off the internet and give logins only to people you trust. |
| orjson 3.13.0 | [CVE-2026-111182](https://osv.dev/vulnerability/CVE-2026-111182) | High | When orjson reads JSON, two specially crafted field names can be mixed up, so a value ends up in the wrong field. No update yet. | **Unlikely.** Gradio reads incoming requests with a different JSON library. It only uses orjson to read JSON that the WebUI produced itself. An extension could use it differently. |
| transformers 4.57.6 | [CVE-2026-80047](https://osv.dev/vulnerability/CVE-2026-80047) | High | A model repository's custom generation script is saved to disk before you are asked whether to trust it. It is not run at that point. No fix for transformers 4.x. | **Low.** Forge Neo does not use this feature. |

### Forge Neo issues (not Gradio)

Found in a review of Forge Neo 2.31 and not fixed by this container:

- **Stored XSS in the extra-networks cards** (`modules/ui_extra_networks.py`): model file names and search terms are not escaped. A model with a crafted file name or metadata could run script in your browser. Same pattern as AUTOMATIC1111's CVE-2026-111984.
- **No size limit when reading `.safetensors` metadata** (`modules/sd_models.py`): a crafted model file can use a lot of memory. Same pattern as AUTOMATIC1111's CVE-2026-111985.

**This container doesn't patch them yet.** Both have small, well-understood fixes, but patching Forge Neo's code inside the image means it no longer runs exactly the upstream code. That is being considered. Until then, the safest protection is to only add models from sources you trust. The plan is also to report both upstream.

Forge Neo did remove AUTOMATIC1111's `.yaml` model-config code-execution path (CVE-2026-111986), and it always loads checkpoints with PyTorch's safer `weights_only=True` mode.

### Risks from how this container works

| Risk | Why it exists | What you can do |
|---|---|---|
| The first-start password is in the container log | It is the one place you can see it without opening a file | Change it right away, and do not post that log publicly until you have. |
| Password guessing | Gradio itself has no limit on login attempts | This container locks a username after 5 failures for 15 minutes ([Login protection](#login-protection)). Keep it off the internet as well. |
| Extensions run their own code, and anyone who can log in can install one | That is how WebUI extensions work; installing from the WebUI is on by default | Only install extensions you trust. Remove `--enable-insecure-extension-access` from Extra Args to lock the Extensions tab. |
| `/data/python-user` holds packages installed by extensions, and runs on every start | The image itself is read-only, so extension packages live here | If you suspect a problem, delete that folder and restart the container. Extensions reinstall what they need during that start. |
| API password in an environment variable | Only if you enable the API **and** set `API_AUTH_FILE_MODE=mirror-webui-file`; the WebUI has no file option for API auth | Leave the API off unless you need it |
| A compiler is included in the image | Some extensions compile code when they install | None needed; a compromised extension could already run code anyway |
| A few packages installed by Forge Neo's built-in ControlNet preprocessors are not version-pinned | Forge Neo does not pin them | They are scanned with the rest of the image |
| The build ignores vulnerabilities that have no fix yet | Otherwise no image could ever be published | The weekly scan still reports them |

### How to keep your risk low

- Use it only on your home network. Do not forward its port to the internet.
- Change the default password, and use HTTPS (the default).
- For two-factor login or passkeys, put an authenticating reverse proxy such as [Authelia](https://www.authelia.com/) or [Authentik](https://goauthentik.io/) in front. The WebUI itself only supports a username and password.
- Only add models and extensions from sources you trust.
- Update when a new image is published.

If you find something I missed, please see [SECURITY.md](SECURITY.md) or open an issue.

---

## Prerequisites

Before you start, make sure you have:

| Requirement | Details |
|---|---|
| **Unraid** | Built and used on Unraid 7.3.4. Older versions may work if the NVIDIA Driver plugin offers driver 580 or newer for them. |
| **NVIDIA GPU** | Turing architecture or newer (RTX 20-series, GTX 16-series, or later). Maxwell, Pascal, and Volta are no longer supported by CUDA 13. On RTX 20 / GTX 16 cards, Forge Neo prefers PyTorch 2.10 and prints a version warning; this image ships 2.14 for every card, and that combination is untested. Built and tested on an RTX 4090. |
| **NVIDIA driver** | **≥ 580** on the host (CUDA 13.0 requirement). Install the [Nvidia-Driver plugin](https://forums.unraid.net/topic/98978-plugin-nvidia-driver/) from Community Applications if you have not already. |
| **Disk space** | The image itself is large (Python, PyTorch and CUDA libraries are built in), so leave room in your Docker storage. On the path you map to `/data`, plan for models: a single model can be 2–7 GB. SSD storage is strongly recommended. |
| **RAM** | 16 GB minimum for basic SD 1.5 workflows. 32 GB+ recommended for SDXL or heavy extension use. |
| **Internet** | Required to pull the image. The WebUI itself needs no downloads to start, but extensions may install their own packages. |

### GPU sanity check

**Optional:** Before installing the container, you can confirm your Unraid host can see the GPU through Docker. Open the Unraid terminal (or SSH in) and run:

```bash
docker run --rm --gpus all nvidia/cuda:13.0.2-runtime-ubuntu22.04 nvidia-smi
```

You should see your GPU name, driver version, and CUDA version in the output. If this fails, troubleshoot the host NVIDIA setup (driver install, plugin configuration) before proceeding. The container will not work without GPU access.

The included Unraid template sets `--runtime=nvidia` in Extra Parameters by default. This gives the container access to the NVIDIA runtime when the NVIDIA Container Toolkit / Unraid NVIDIA plugin is set up correctly.

---

## Quick Start

> [!NOTE]
> This app is listed in Unraid Community Applications. In Unraid, open **Apps**, search for **Forge Neo**, and install **SD-WebUI-Forge-Neo-Unraid**. Community Applications asks which tag you want: `latest` (stable, recommended) or `dev` (testing, may break). If it doesn't show up yet, use the manual template import in step 2.

1. **Confirm your GPU works.** Run the [GPU sanity check](#gpu-sanity-check) above if you have not already.

2. **Install from Apps, or import the template by hand.** Community Applications is the easy way (see the note above). To import the template manually, SSH into your Unraid host and run:
   ```bash
   wget -O /boot/config/plugins/dockerMan/templates-user/my-SD-WebUI-Forge-Neo-Unraid.xml \
     https://raw.githubusercontent.com/aegisnir/unraid-templates/main/templates/sd-webui-forge-neo-unraid.xml
   ```
   Then go to the **Docker** tab → **Add Container** and select `SD-WebUI-Forge-Neo-Unraid` from the template list.

   Alternatively, open the template file from this repo in a text editor, copy the contents, and paste it directly using Unraid's **Edit Mode** in the Add Container dialog.

3. **Choose a network type.** In the Unraid Docker UI, set the **Network Type** for the container:

   | Network Type | What It Does | When to Use |
   |---|---|---|
   | **Bridge** (default) | The container gets its own internal IP. You map container ports to host ports (e.g., container `7860` → host `7860`). Other devices reach it via `http://<unraid-ip>:<host-port>`. | Most users. Simple, isolated, works out of the box. |
   | **Host** | The container shares the Unraid host's network directly. No port mapping needed. The WebUI is available on port 7860 at Unraid's IP automatically. | When you want the simplest network path or need the container to see all host network interfaces. Slightly less isolation. |
   | **Custom (br0, etc.)** | The container gets its own IP on your physical LAN, separate from Unraid's IP. You assign it a static or DHCP address. No port mapping needed. | When you want the container to appear as its own device on the network, or when you need it accessible at a dedicated IP. Common for services like Plex, Home Assistant, etc. |

   **If you choose Bridge** (recommended for most users), map container port `7860` to a host port of your choice (default: `7860`).

4. **Get your login from the log.** On first launch the container creates a random password for `admin` and shows it once in the container log. Change it after your first login. See [Authentication](#authentication-defaults).

5. **Start the container.** Everything the WebUI needs is built into the image, so it usually starts in a minute or two. See [First Launch: What to Expect](#first-launch-what-to-expect) for what healthy logs look like.

6. **Access the WebUI** from a trusted device on your LAN:
   - Bridge: `https://<unraid-ip>:7860`
   - Host: `https://<unraid-ip>:7860`
   - Custom network: `https://<container-ip>:7860`

   You can also use a hostname instead of the IP, for example `https://<your-server-name>:7860`. That is the name of your Unraid server (Settings → Identification; Unraid's default is `Tower`), which many home networks also answer as `<your-server-name>.local`, or any DNS name you set up. Add that name to `WEBUI_TLS_HOSTNAMES` so the certificate matches it. Recommended: the server's full hostname (FQDN, the complete address like `myserver.example.com`) first, then the server's IP, comma-separated with no spaces, for example `myserver.example.com,192.168.1.10`. Note the **https**: plain `http://` does not work while HTTPS is on. The first time, your browser warns about the self-signed certificate; see [HTTPS / TLS](#https--tls).

If you build your own image, the Dockerfile pins a Forge Neo release through `WEBUI_TAG` and `WEBUI_REF` (that release's commit). These are build-time settings for image builders, not runtime variables. See [Upstream version pinning](#upstream-version-pinning).

---

## First Launch: What to Expect

Python 3.13, PyTorch and every package Forge Neo needs are built into the image, so there is no long first-run install. The first start mainly sets up folders under `/data` and `/config`, then loads the WebUI.

### What healthy logs look like

The container prints a short summary, then the WebUI's own output:

```
Dependency sanity check: torch=2.14.0+cu130, torchvision=0.29.0+cu130
...
Python 3.13.x ...
Version: neo 2.31
HTTPS enabled with a self-signed certificate. Your browser will warn once; compare this fingerprint before accepting:
  SHA-256 fingerprint: 8B:56:E7:...
...
Launching Web UI with arguments: --listen --port 7860 --data-dir /data --enable-insecure-extension-access --gradio-auth-path <redacted> --tls-keyfile /config/tls/selfsigned.key --tls-certfile /config/tls/selfsigned.crt
...
Running on local URL: https://localhost:7860
```

A `[READY]` box appears once the WebUI accepts connections. If the container finds no model, it says so before launch. That is **normal**. See [Getting Your First Model](#getting-your-first-model).

### If something goes wrong

- Extensions can install their own Python packages on start. Those go to `/data/python-user`, never into the image. If an extension breaks things (for example by installing a different PyTorch), delete that folder on the host and restart. The container checks the PyTorch version on every start and tells you when this happens.
- If you reuse settings from an older WebUI (for example AUTOMATIC1111), Forge Neo cannot use them. The container moves `config.json` and `ui-config.json` aside as dated backups (`*.pre-neo-<date>.bak`, in the appdata `webui/` folder), starts with default settings, and says so in the log. Nothing is deleted.

---

## Getting Your First Model

After the container starts, you will see a login page. Log in with `admin` and the password shown in the container log on first launch. If you have not added a model yet, the WebUI starts but cannot generate images. This is expected.

You need at least one model (checkpoint) to generate images. Models are usually `.safetensors` files (Neo also loads `.gguf` and `.ckpt`), typically 2–7 GB each. Forge Neo also runs newer model families such as Flux, Qwen and Wan.

### Option: a CivitAI browser extension

A CivitAI browser extension lets you search [CivitAI](https://civitai.com/) and download models straight into the right folder from inside the WebUI. This is how I do it.

> [!NOTE]
> I am not affiliated with any of these projects and do not vouch for their code. This is just the process I use. Extensions run their own code inside the container, so review an extension before you install it.

**Extensions and Forge Neo, in short:**

- Many AUTOMATIC1111 extensions do not work on Forge Neo. Often someone has made a fork (a modified copy) for Neo, so search GitHub for the extension's name plus "neo" or "forge".
- The community keeps a list of Neo-compatible forks: [Extensions for Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/discussions/1128) (a discussion in the Forge Neo repository, maintained by a user, not by Haoming02). Start there.
- **The Extensions → Available tab is the AUTOMATIC1111 list.** Everything you find there was written for the original AUTOMATIC1111 WebUI and may or may not work on Forge Neo. Extensions made for Forge Neo are **not** listed there at all (checked in the Forge Neo 2.31 source: it loads AUTOMATIC1111's extension index). Install Neo extensions with **Install from URL** instead.
- If an extension from that tab does not work, that is not a Forge Neo or container bug. Please do not report it to Forge Neo; look for a Neo fork instead.
- Forge Neo's own README says it ignores issues about third-party extensions, so report extension problems to the extension's author.

**CivitAI browser extensions I know of (as of 2026-10-29):**

| Extension | Forge Neo? | Notes |
|---|---|---|
| [CivitAI Browser Neo](https://github.com/eduardoabreu81/sd-civitai-browser-neo) | Made for Forge Neo | Rebuilt from CivitAI Browser+ for Neo. The one I use. |
| [CivBrowser](https://github.com/SignalFlagZ/sd-webui-civbrowser) | "Experimental" per its README | Actively updated. Not tested here. |
| [CivitAI Browser+](https://github.com/BlafKing/sd-civitai-browser-plus) | No | Archived on GitHub (no more updates). Listed so you know why to skip it. |

> [!WARNING]
> In April 2026 CivitAI moved its adult content to a separate domain (`civitai.red`), and some extensions could no longer download from there ([example report](https://github.com/eduardoabreu81/sd-civitai-browser-neo/issues/6)). CivitAI changes break these extensions from time to time; check the extension's issue tracker if downloads fail.

#### Installing an extension from its URL

1. In the WebUI, go to **Extensions** → **Install from URL**.
2. Paste the extension's repository URL, for example `https://github.com/eduardoabreu81/sd-civitai-browser-neo.git`.
3. Click **Install**, then go to **Installed** → **Apply and restart UI**. The container restarts the WebUI for you (see [Automatic restart](#automatic-restart)).

### Manual download

If you prefer to download models manually:

1. Download a `.safetensors` file from [CivitAI](https://civitai.com/), [Hugging Face](https://huggingface.co/), or another trusted source.
2. Place it in the models directory on your Unraid host:
   ```
   <data-path>/models/Stable-diffusion/
   ```
   `<data-path>` means the host folder you mapped to `/data` (the template default is `/mnt/user/ai/data`).
   You can copy files via SMB share, SCP, or the Unraid terminal:
   ```bash
   # Example: download a model via the Unraid terminal
   wget -P <data-path>/models/Stable-diffusion/ <model-download-url>
   ```
3. In the WebUI, click the **refresh** button next to the checkpoint dropdown (top left) to detect the new model, then select it.

### Model types you might encounter

| Type | Where it goes | Typical size |
|---|---|---|
| Checkpoint (SD 1.5) | `models/Stable-diffusion/` | 2–4 GB |
| Checkpoint (SDXL) | `models/Stable-diffusion/` | 6–7 GB |
| LoRA / LyCORIS | `models/Lora/` | 10–200 MB |
| VAE | `models/VAE/` | 300–800 MB |
| Textual Inversion / Embedding | `models/embeddings/` | 10–100 KB |

---

## Directory Layout

The container uses two main mount points. Here is where everything lives:

```
/config/                          (host: /mnt/user/appdata/SD-WebUI-Forge-Neo-Unraid/)
├── webui/                        WebUI config files
│   ├── config.json               UI settings
│   ├── ui-config.json            UI layout/defaults
│   ├── styles.csv                Prompt styles
│   ├── spectrum-presets.json     Presets of the built-in Spectrum extension
│   └── config_states/            Extension state snapshots
├── auth/
│   └── webui-auth.txt            Login credentials (chmod 600)
└── tls/                          HTTPS certificate and key (folder chmod 700)
    ├── selfsigned.crt / .key     Created automatically
    └── custom.crt / .key         Optional: your own certificate

/data/                            (host: <data-path>, template default /mnt/user/ai/data/)
├── models/
│   ├── Stable-diffusion/         Model checkpoints (.safetensors, .gguf, .ckpt)
│   ├── VAE/                      VAE models
│   ├── Lora/                     LoRA/LyCORIS models
│   └── embeddings/               Textual inversions
├── output/                       Generated images
├── extensions/                   Installed extensions
├── python-user/                  Packages installed by extensions (safe to delete)
├── pip-cache/                    Cached pip downloads for extensions
└── tmp/                          Temporary files (cleaned on start)
```

**The two paths are separate on purpose.** `/config` holds small configuration files that belong in your appdata backup. `/data` holds large, fast-growing content (models, outputs, extensions) that should live on a drive with plenty of space, preferably an SSD.

### Optional: separate Models and Outputs folders

**The Data Directory handles everything on its own.** Models and outputs live inside it unless you say otherwise. The template has two more paths, **Models Directory** (`/data/models`) and **Outputs Directory** (`/data/output`). They are optional, for more granular control. Leave them empty and nothing changes.

Fill one in when you want, for example:
- models on their own share, to share them with another app or keep them on a different pool, or
- outputs on a share you browse from another computer.

What happens when you fill one in:
- That folder is mapped over the matching folder inside the Data Directory. Whatever was in the Data Directory's own `models` (or `output`) folder is hidden while the mapping is set, so move your files over first.
- **The container never changes the ownership of these folders.** If the WebUI user (`99:100` by default) can't write to one, the log shows a warning with the fix. The WebUI needs write access to Models too, because it creates model subfolders and some features download into them.

---

## Configuration

### Authentication defaults

This container enables the WebUI login page by default. The API is disabled by default unless you set the **API** option (`NEO_API`) to `true`.

> [!IMPORTANT]
> **Maintainer's choice.** The container creates a random password on first launch and shows it once in the log, so the WebUI is never left without a login and no shared default exists. The trade-off is that the password stays in the log until the container is recreated, so do not post that log publicly until you have changed it.

**First login:**

- Username: `admin`
- Password: random and memorable (for example `rull9KRAH-loth`), shown once in the container log after the `[READY]` box, and saved in the auth file

Change this as soon as possible after first login.

**If you forget your password**, open the auth file: it's saved there. To get a new random one instead, delete the auth file and restart the container. The new password is shown once in the log.

**An existing auth file is never changed.** Reinstalling or upgrading with the same Config Directory creates no new password and shows no login box, so your existing login keeps working. If the file still uses the old default password from an older version, the log keeps warning until you change it.

**Auth file location:**

| | Path |
|---|---|
| Container | `/config/auth/webui-auth.txt` |
| Host (default) | `/mnt/user/appdata/SD-WebUI-Forge-Neo-Unraid/auth/webui-auth.txt` |
| Env override | `WEBUI_AUTH_FILE` |

**To change your password**, edit the auth file on the Unraid host:

```bash
nano /mnt/user/appdata/SD-WebUI-Forge-Neo-Unraid/auth/webui-auth.txt
```

Auth file format: one credential per line as `username:password`:

```text
admin:replace-with-strong-password
viewer:another-password
```

Lines starting with `#` are comments. Blank lines are ignored. Each `username:password` entry is its own login, so add an entry to add a user. Usernames and passwords can't contain `:` or `,`, because those separate the entries.

Restart the container after editing the file. Startup reads it once, so changes take effect on the next start.

> [!TIP]
> **More detail below:** click **Auth file details: permissions, SMB access, API mirroring** to expand it.

<details>
<summary><b>🔽 Click to expand: Auth file details: permissions, SMB access, API mirroring</b></summary>

#### File permissions

The auth file is created with `chmod 600` (owner read/write only). This prevents other processes and containers sharing the `/data` volume from reading your credentials.

**Unraid terminal (recommended):** The Unraid terminal runs as `root`, so root always has access regardless of permissions.

**SMB share:** Unraid serves SMB. If you access the share with your Unraid admin credentials, you can read and write `chmod 600` files normally. However, because the container runs as `nobody` (UID 99) and Unraid's Samba guest account is also `nobody` (UID 99), a **Public** or **Secure** share maps anonymous connections to the same UID that owns the auth file, meaning SMB guests can read it. Set the `appdata` share to **Private** if you want to restrict SMB access to this file.

**In summary:** Unraid terminal or SSH is the simplest and most reliable method. Authenticated SMB (Private share) works. The `chmod 600` permission does **not** protect the auth file from SMB access on a Public or Secure share. The Samba guest account maps to the file's owner UID.

#### API auth mirroring

If API is enabled (`--api`), the container can copy the auth-file credentials into `--api-auth`. This is **off** by default. Control it with:

- `API_AUTH_FILE_MODE=mirror-webui-file`: copy the credentials
- `API_AUTH_FILE_MODE=disabled` (default): leave API auth to you

> [!WARNING]
> **API auth exposure:** The WebUI's `--api-auth` flag accepts credentials as a plain string (not a file path). When mirroring is active, the container appends `--api-auth user:password` to the `COMMANDLINE_ARGS` environment variable. This means credentials are readable via `docker inspect` and `/proc/<pid>/environ` by any process or user that can inspect the container. This is a known upstream limitation of the WebUI's API auth mechanism (inherited from AUTOMATIC1111). There is no file-based equivalent for `--api-auth`. If this exposure is unacceptable for your environment, set `API_AUTH_FILE_MODE=disabled` and do not enable the API, or place the entire service behind a reverse proxy that handles API auth at the network layer.

#### Manual auth flags

If you want to manage authentication manually, you can still pass your own auth flags in `COMMANDLINE_ARGS`:

- `--gradio-auth username:password`
- `--gradio-auth-path /path/to/auth-file`
- `--api-auth username:password`

If you provide your own auth flags in `COMMANDLINE_ARGS`, the container will not add duplicate auth arguments.
If `--api-auth` is provided without `--api`, startup logs now warn that API auth flags are ignored until API is explicitly enabled.

</details>

### Login protection

Gradio's login page has no limit on password guesses. This container adds one. It is this project's own code (in `WebUI/launch.py`), not part of Forge Neo or Gradio.

> [!IMPORTANT]
> **Maintainer's choice.** 5 failed attempts locks that username for 15 minutes. That slows guessing a lot, but a few typos can lock you out too.

**How it works:**
- Every failed login waits 1 second before answering.
- After `WEBUI_LOGIN_MAX_ATTEMPTS` (default **5**) failed logins for the same username within the lockout window, that username is locked for `WEBUI_LOGIN_LOCKOUT_MINUTES` (default **15**). While locked, even the correct password is refused.
- A successful login clears that username's failures. Other usernames are not affected, so trying a *different* username each time never locks anything; only repeated tries on one username do.
- Unknown usernames are treated the same way, so attempts don't reveal which usernames exist.
- The container log shows each failed login and each lockout, with the username but never the password.
- Passwords are compared in constant time, so response timing reveals nothing.
- The login page shows a line above the form stating the limit (for example *"5 failed logins lock that username for 15 minutes. Restarting the container clears it."*). Gradio's login page can only say "Incorrect credentials", so a locked username gets that same message; the line above the form is how you know a lockout is possible.

**If you lock yourself out**, restart the container. Lockouts are kept in memory only, so a restart clears them all. You can also wait out the lockout time.

**Limits:** it locks per username, not per device, because Gradio does not tell the login check who is connecting. Someone guessing can therefore lock *your* username for a while (a nuisance, not a break-in). It does not cover the separate API login (`--api-auth`). Set `WEBUI_LOGIN_MAX_ATTEMPTS=0` to turn it off.

**Two-factor login and passkeys** are not possible on Gradio's login page. For those, put an authenticating reverse proxy in front, such as [Authelia](https://www.authelia.com/) or [Authentik](https://goauthentik.io/).

### Launch options

Forge Neo has about 140 launch flags. Instead of typing them, the Unraid template asks for the useful ones as options: dropdowns with a one-line explanation each. The container turns them into Neo's flags at startup.

- **Defaults match Forge Neo's** (every flag off), with three exceptions marked *maintainer's choice* below.
- **Common options** are always visible. **Advanced options** are under **Show more settings** in the template.
- Options that only work together say so. For example, *API request logging* does nothing unless *API* is `true`.
- Everything not offered as an option still works through [Extra Launch Flags](#commandline_args).

> [!NOTE]
> **Set by the container, never shown:** `--listen --port 7860 --data-dir /data`. Changing these breaks the WebUI (it becomes unreachable, or loses your data folder), so they are not options. To use a different port, change **WebUI** in the template: that is the port on your server, and it maps to 7860 inside the container.

**Common options:**

| Option (variable) | Flag | Default | Notes |
|---|---|---|---|
| Install extensions from the WebUI (`NEO_EXTENSION_ACCESS`) | `--enable-insecure-extension-access` | `true` | *Maintainer's choice* (Neo: `false`). Anyone who can log in can install code. See [Extensions](#extension-management-is-on-by-default) |
| API (`NEO_API`) | `--api` | `false` | Needed by every other API option, and by `API_AUTH_FILE_MODE` |
| API only, no WebUI (`NEO_API_ONLY`) | `--nowebui` | `false` | Turns the API on by itself; the browser UI is not started |
| CUDA malloc (`NEO_CUDA_MALLOC`) | `--cuda-malloc` | `true` | *Maintainer's choice* (Neo: `false`), see the warning below |
| CUDA streams (`NEO_CUDA_STREAM`) | `--cuda-stream N` | `off` | `2` or `4`. Faster offloading of model weights between RAM and VRAM |
| Pin shared memory (`NEO_PIN_SHARED_MEMORY`) | `--pin-shared-memory` | `false` | Better RAM use when models are offloaded |
| VRAM mode (`NEO_VRAM_MODE`) | `--gpu-only` / `--highvram` / `--lowvram` / `--novram` | `normal` | One dropdown, because Neo only accepts one. `lowvram` for GPUs with little memory; `highvram` keeps models in VRAM |
| Attention package (`NEO_ATTENTION_PACKAGE`) | `--xformers` / `--sage` / `--flash` | `none` | `none` uses PyTorch's built-in attention, which Neo calls "usually as fast, and also more stable". A package is **downloaded and installed at startup** into `/data/python-user`; it is not part of the scanned image. xformers does not support RTX 50 cards |
| Theme (`NEO_THEME`) | `--theme` | `default` | `dark` or `light` |

> [!WARNING]
> **CUDA malloc is on by default** (*maintainer's choice*). Forge Neo itself recommends it: on RTX cards its log prints "Hint: your device supports --cuda-malloc for potential speed improvements". On older cards Neo can't use it, Neo skips it automatically. If you see CUDA memory errors or crashes after a change, set **CUDA malloc** to `false` first.
>
> It also blocks two **Torch Compile Integrated** presets: Neo marks `max-autotune` and `reduce-overhead` as not working with `--cuda-malloc` (both use CUDA graphs). To use them, set **CUDA malloc** to `false`.

**Advanced options** (under **Show more settings**):

| Option (variable) | Flag | Default | Notes |
|---|---|---|---|
| API request logging (`NEO_API_LOG`) | `--api-log` | `false` | **Needs API = `true`.** Logs every API request |
| API server stop/restart (`NEO_API_SERVER_STOP`) | `--api-server-stop` | `false` | **Needs API = `true`.** Lets API clients stop or restart the server |
| Expandable segments (`NEO_EXPANDABLE_SEGMENTS`) | `--expandable-segments` | `false` | Experimental PyTorch allocator; may prevent out-of-memory errors |
| Fast fp8 (`NEO_FAST_FP8`) | `--fast-fp8` | `false` | For `float8_e4m3fn` models |
| Fast fp16 (`NEO_FAST_FP16`) | `--fast-fp16` | `false` | fp16 accumulation |
| Autotune (`NEO_AUTOTUNE`) | `--autotune` | `false` | cuDNN benchmark. Neo: "slower in my experience" |
| Comfy-Kitchen attention (`NEO_CK_ATTENTION`) | `--use-ck-attention` | `false` | Overrides other attention packages |
| Triton backend (`NEO_TRITON_BACKEND`) | `--enable-triton-backend` | `false` | For Comfy-Kitchen; *might* speed things up |
| pyNVML VRAM tracking (`NEO_PYNVML`) | `--pynvml` | `false` | More accurate free-VRAM readings. Installs a package at startup |
| Nunchaku (`NEO_NUNCHAKU`) | `--nunchaku` | `false` | For SVDQ models. Installs a package at startup |
| Tiled Conv2d (`NEO_TILED_CONV2D`) | `--tiled-conv2d` | `0` | `64`-`512`: less VRAM for the VAE, slower |
| Reserve VRAM, GB (`NEO_RESERVE_VRAM`) | `--reserve-vram` | empty | VRAM to leave for other programs, for example `2` |
| Disable smart memory (`NEO_DISABLE_SMART_MEMORY`) | `--disable-smart-memory` | `false` | Offload to RAM aggressively |
| Force non-blocking (`NEO_FORCE_NON_BLOCKING`) | `--force-non-blocking` | `false` | |
| Precision (`NEO_PRECISION`) | `--force-fp32` / `--force-fp16` | `auto` | |
| Diffusion model precision (`NEO_UNET_PRECISION`) | `--fp32-unet`, `--bf16-unet`, ... | `auto` | |
| VAE precision (`NEO_VAE_PRECISION`) | `--fp32-vae`, `--bf16-vae`, `--fp16-vae` | `auto` | `fp16` may cause black images |
| Text encoder precision (`NEO_TEXT_ENC_PRECISION`) | `--fp32-text-enc`, ... | `auto` | |
| VAE on CPU (`NEO_CPU_VAE`) / Text encoder on CPU (`NEO_CPU_TEXT_ENC`) | `--cpu-vae` / `--cpu-text-enc` | `false` | Saves VRAM, much slower |
| Disable sage / flash / xformers (`NEO_DISABLE_SAGE`, `NEO_DISABLE_FLASH`, `NEO_DISABLE_XFORMERS`) | `--disable-...` | `false` | Skip an installed attention package |
| Models folder override (`NEO_MODEL_REF`) | `--model-ref` | empty | **Needs a Path mapping first.** A container path, for example `/models`. Replaces the `models` folder instead of adding to it. The optional **Models Directory** path below is usually simpler |
| ComfyUI models (`NEO_COMFY_MODELS`) | `--forge-ref-comfy-home` | empty | **Needs a Path mapping first.** Map your ComfyUI folder (for example to `/comfyui`), then enter that container path to load its models too |
| A1111 models (`NEO_A1111_MODELS`) | `--forge-ref-a1111-home` | empty | **Needs a Path mapping first.** Same idea for an AUTOMATIC1111 install |
| Lock settings (`NEO_FREEZE_SETTINGS`) | `--freeze-settings` | `false` | Nobody can change settings in the WebUI |
| Hide folder settings (`NEO_HIDE_UI_DIR_CONFIG`) | `--hide-ui-dir-config` | `false` | Hides output-folder settings in the WebUI |
| Extensions (`NEO_EXTENSIONS`) | `--disable-extra-extensions` / `--disable-all-extensions` | `enabled` | `builtin-only` or `disabled`, for troubleshooting a broken extension |
| Update extensions on start (`NEO_UPDATE_EXTENSIONS`) | `--update-all-extensions` | `true` | *Maintainer's choice* (Neo: `false`). Pulls updates for every installed extension on each start. Trade-off: new extension code runs without you reviewing it, and an update can break an extension. Set `false` to update by hand from the Extensions tab |
| Reverse-proxy subpath (`NEO_SUBPATH`) | `--subpath` | empty | For a reverse proxy serving the WebUI under a path, for example `sd` |
| No checkpoint hashing (`NEO_NO_HASHING`) | `--no-hashing` | `false` | Faster model loading; model hashes are missing from image info |
| Log level (`NEO_LOGLEVEL`) | `--loglevel` | `default` | `DEBUG` to `CRITICAL` |

A value the container doesn't understand (for example `NEO_VRAM_MODE=medium`) stops startup with a message naming the option and the allowed values. It does not restart in a loop.

### `COMMANDLINE_ARGS`

This is the template's **Extra Launch Flags** field: anything not covered by the options above. It is empty by default, and is added after the options.

- **The options always win.** If a flag here is also controlled by an option (for example `--api` or `--cuda-malloc`), it is removed, and the log names the option to use instead. That way there is one place to change each setting.
- **Flags the container manages are removed** with a log message: `--listen`, `--port`, `--data-dir`, `--ui-config-file`, `--ui-settings-file`, `--reinstall-torch`, `--reinstall-xformers`, `--uv`, `--uv-symlink`, `--uv-local-cache`, `--dump-sysinfo`.
- **Flags not allowed in this container are removed** with a reason: `--share`, `--ngrok`, `--ngrok-options`, `--ngrok-region` (public internet tunnels; use a reverse proxy or a Cloudflare Tunnel instead), `--autolaunch` (no browser in a container), `--server-name` (conflicts with `--listen`), `--directml`, `--cpu` (this image is for NVIDIA GPUs), `--add-stop-route`, `--administrator` (no effect or undocumented).
- **Old AUTOMATIC1111 and Forge flags that Forge Neo dropped are removed** (for example `--opt-sdp-attention`, `--xformers-flash-attention`, `--medvram`, `--no-half-vae`), with a log line saying what replaced each one. Full list: [A1111, Forge and Forge Neo: what changed](#a1111-forge-and-forge-neo-what-changed).
- **Your own HTTPS and login flags are respected:** `--tls-keyfile`/`--tls-certfile` and `--gradio-auth`/`--gradio-auth-path`/`--api-auth` switch off the container's own handling of those, as described in their sections.
- Forge Neo stops at startup on any other flag it doesn't know, so check spelling.

Existing containers keep working: the old default value (`--listen --port 7860 --data-dir /data --enable-insecure-extension-access`) has its duplicates removed with a note.

> [!NOTE]
> **Log redaction:** Sensitive auth flags (`--gradio-auth`, `--gradio-auth-path`, `--api-auth`) have their values replaced with `<redacted>` in startup log output. The flag names remain visible so you can confirm they are active.

> [!TIP]
> **More detail below:** click **Flags you can only set here** to expand it.

<details>
<summary><b>🔽 Click to expand: Flags you can only set here</b></summary>

Paths are container paths, so add a Path mapping in the template first.

| Flag | What it does |
|---|---|
| `--ckpt-dirs`, `--lora-dirs`, `--vae-dirs`, `--text-encoder-dirs` | Extra model folders (repeatable) |
| `--embeddings-dir`, `--codeformer-models-path`, `--gfpgan-models-path`, `--esrgan-models-path` | Move one kind of model |
| `--forge-ref-comfy-yaml` | Load model paths from a ComfyUI `extra_model_paths.yaml` |
| `--styles-file`, `--localizations-dir` | Extra styles files, translations |
| `--gradio-allowed-path` | Let the WebUI serve files from another folder |
| `--freeze-settings-in-sections`, `--freeze-specific-settings` | Lock only some settings |
| `--cors-allow-origins`, `--cors-allow-origins-regex` | Allow other websites to call the API |
| `--timeout-keep-alive`, `--no-gradio-queue` | Connection tuning |
| `--gradio-debug`, `--log-startup`, `--ui-debug-mode` | Debugging |
| `--use-textbox-seed`, `--disable-console-progressbars`, `--no-prompt-history`, `--adv-samplers` | UI and log behavior |
| `--unix-filenames-sanitization`, `--filenames-max-length` | Output file names |
| `--deterministic`, `--force-upcast-attention`, `--use-pytorch-cross-attention`, `--force-xformers-vae`, `--sage-function` | Attention and reproducibility tuning |
| `--mmap-torch-files`, `--disable-mmap`, `--disable-gpu-warning` | Model loading |
| `--gpu-device-id`, `--device-id`, `--text-enc-device`, `--vae-device` | Device selection inside the container (to choose which GPUs the container gets, use `NVIDIA_VISIBLE_DEVICES`) |
| `--skip-torch-cuda-test`, `--skip-version-check`, `--skip-prepare-environment`, `--skip-install` | Troubleshooting startup |

Full descriptions: `python launch.py --help` in Forge Neo, or its [README](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo#commandline).

</details>

### HTTPS / TLS

> [!IMPORTANT]
> **Maintainer's choice.** HTTPS with a self-signed certificate is on by default. It encrypts traffic on your network without setup, at the cost of one browser warning. Use your own certificate or `WEBUI_TLS=off` to change it (both below).

HTTPS is **on by default** (`WEBUI_TLS=auto`). This is this container's own feature, not part of Forge Neo (Forge Neo only accepts certificate files you hand it). On the first start, the container creates a self-signed certificate in `/config/tls/` and serves the WebUI over `https://`.

**The first visit:** your browser warns that the certificate is not trusted, because no public authority signed it. Before you accept, compare the certificate's SHA-256 fingerprint (in the browser's certificate details) with the one printed in the container log. If they match, you are talking to your own container. Accept the warning once per browser.

**How it works:**

- The certificate uses ECDSA P-256 and is valid for 825 days, the longest that Apple devices accept. It is renewed automatically 30 days before it expires.
- The private key is created with owner-only permissions (`600`) inside a folder only the container user can open (`700`). It is never printed to the log.
- The certificate covers `localhost`, `127.0.0.1`, the container's hostname, `WEBUI_HOST_IP` if you set it, and any names you list in `WEBUI_TLS_HOSTNAMES`. Recommended format: the full hostname (FQDN) first, then the server's IP, comma-separated with no spaces, for example `myserver.example.com,192.168.1.10`. Listing both lets you open the WebUI either way without a name-mismatch warning. Change that list and a new certificate is made on the next start. Entries that are not a plain hostname or IPv4 address stop startup with an error.
- Certificate checks stay on. Other setups often add `--disable-tls-verify`; this container adds its certificate to the trust list Gradio uses instead, so Gradio's own startup check still verifies the connection.
- The healthcheck and the `[READY]` banner work over HTTPS (the banner shows the `https://` address).

**Use your own certificate:** put `custom.crt` (the certificate, plus any intermediate certificates) and `custom.key` in `/config/tls/` (on Unraid: `/mnt/user/appdata/SD-WebUI-Forge-Neo-Unraid/tls/`), then restart. The container checks that the key belongs to the certificate, refuses to start if it does not, and warns when the certificate is expired or expires within 30 days. Remove both files to go back to the self-signed certificate.

**Turn HTTPS off:** set `WEBUI_TLS=off`. Logins and images then cross your network unencrypted.

**Manage it yourself:** if `COMMANDLINE_ARGS` contains `--tls-keyfile` or `--tls-certfile`, the container leaves HTTPS entirely to you.

**Reverse proxy:** if you put Nginx Proxy Manager, Traefik, Caddy or similar in front, you can either keep HTTPS on and point the proxy at `https://`, or set `WEBUI_TLS=off` and let the proxy handle HTTPS. Keep the proxy on your LAN or behind a VPN.

> [!WARNING]
> Avoid the Auto TLS-HTTPS extension. It was written for AUTOMATIC1111, and on Forge Neo it can crash startup on Python 3.13 (it pulls an old `trio` package). The built-in HTTPS above replaces it.

### `--data-dir`

This container uses the WebUI's `--data-dir` so the large, fast-growing working set lives on a host path you choose.

| | Path |
|---|---|
| Container path | `/data` |
| Default host path | `/mnt/user/ai/data/` |

**It's best kept outside `appdata`.** This directory can grow very large very quickly with models, outputs, extensions, and caches. If you store it in `appdata`, it may fill that area much faster than expected, especially if your Docker-related storage is limited. You can absolutely use `appdata` if that fits your setup, just be aware of the growth.

The Python environment is part of the image, not `/data`. Only packages that extensions install live in `/data/python-user`.

## Storage and Permissions

This image uses Unraid-friendly defaults:

- UID `99` (`nobody`)
- GID `100` (`users`)

Make sure your mapped host paths are writable by that UID/GID, or adjust the container settings to match your environment.

**What startup changes, and what it doesn't:**
- If the **Data Directory** (`/data`) or the appdata folder (`/config`) is owned by another user (for example root, after Unraid creates a new folder), startup changes their owner to `99:100`, so the WebUI can write to them.
- **Folders you map in separately are never re-owned**, even when they sit inside `/data` (the optional Models and Outputs directories, or any extra path you add). Another app may use them. If the WebUI can't write to one, the log prints a warning and the fix (`chown -R nobody:users <that folder>` on the server, or set `APP_UID`/`APP_GID` to match the folder's owner).

> [!TIP]
> **More detail below:** click **File permissions and umask** to expand it.

<details>
<summary><b>🔽 Click to expand: File permissions and umask</b></summary>

**Maintainer's choice:** I manage files over SMB, so no strict `UMASK` is set. The trade-off is that other users and apps on the server can read your images and models.

By default, this container does not set a restrictive `UMASK`, so files in `/data` remain easier to access from outside the container.

If you want stricter file permissions, set the template variable `UMASK` in Unraid (advanced view), for example:

- `UMASK=0027`

This results in files with permissions like `rw-r-----` and directories with `rwxr-x---`.

</details>

## Security Hardening Defaults

The Unraid template's **Extra Parameters** field (advanced view) holds the GPU flag and the security options. Unraid shows no explanation for that field, so here is each flag:

```
--runtime=nvidia --read-only --tmpfs /tmp:rw,noexec,nosuid,nodev,size=2g --security-opt no-new-privileges:true --cap-drop=ALL --cap-add=CHOWN --cap-add=FOWNER --cap-add=SETUID --cap-add=SETGID --pids-limit=2048
```

| Flag | What it does, in plain English | If you remove it |
|---|---|---|
| `--runtime=nvidia` | Gives the container your NVIDIA GPU, through Unraid's NVIDIA driver plugin. Which GPUs is set by `NVIDIA_VISIBLE_DEVICES` | **The WebUI has no GPU** and fails to start. Don't remove it |
| `--read-only` | Makes the container's own files unchangeable. Only `/data`, `/config` and `/tmp` can be written. Like a locked-down kiosk image | Anything that gets in (a bad extension, an exploit) could modify the program files and stay hidden there |
| `--tmpfs /tmp:rw,noexec,nosuid,nodev,size=2g` | A 2 GB scratch area in RAM for temporary files. `noexec`: programs can't be run from it. `nosuid`, `nodev`: no privilege tricks through it. Cleared on every restart | With `--read-only`, programs that need `/tmp` fail. Without the options, `/tmp` becomes an easier place to drop and run tools |
| `--security-opt no-new-privileges:true` | Once a process starts, it can never gain more rights than it started with (no `sudo`-style escalation) | A compromised process has one more way to climb to root inside the container |
| `--cap-drop=ALL` | Removes every special Linux power (*capability*) root normally has inside a container. Think of it as stripping root down to an ordinary account | Root inside the container keeps powers it doesn't need, such as changing network settings |
| `--cap-add=CHOWN` | Gives back one power: changing file owners. Startup uses it to fix the owner of `/data` and `/config` | The ownership repair fails; you fix ownership by hand |
| `--cap-add=FOWNER` | Lets startup fix permissions on files it doesn't own | Same as above, for permission fixes |
| `--cap-add=SETUID`, `--cap-add=SETGID` | Lets startup switch from root to the WebUI user (`99:100`) | **The container can't drop root and refuses to start** |
| `--pids-limit=2048` | At most 2048 processes and threads. Stops a runaway or malicious process from exhausting the server | A fork bomb or a buggy extension could slow down or freeze all of Unraid |

All of these are standard Docker options. Removing a security flag works, but lowers your protection, so remove one only to troubleshoot, and put it back.

- The container will refuse to start as root (UID 0) for safety.
- All SUID/SGID bits are removed from binaries at build time.
- If you use `--read-only`, provide explicit writable mounts for anything that needs to persist. The template already maps `/data` and `/config` as writable volumes. If you add custom paths outside those mounts, you will need additional `-v` volume mounts or `--tmpfs` entries. For example, to add a writable scratch directory:
  ```
  -v /mnt/user/ai/scratch:/scratch:rw
  ```
  Without writable mounts, any write operation to the read-only filesystem will fail with `Read-only file system`.

For the full security baseline regression checklist, see `SECURITY.md`. To run the automated checks: `./scripts/security-check.sh`

**To change the PID limit:** open the container in Unraid, switch to advanced view, change `--pids-limit=<value>` in Extra Parameters, and apply.

### Docker Healthcheck

The image includes a built-in `HEALTHCHECK` that probes whether the Gradio HTTP server is accepting TCP connections on port 7860:

| Setting | Value | Why |
|---|---|---|
| `--start-period` | 5 min | Covers extension installers and model loading on a first start |
| `--interval` | 2 min | Enough to catch crashes without spamming during model loads |
| `--timeout` | 30 s | Absorbs brief pauses during model swaps and extension installs |
| `--retries` | 5 | 5 failures x 2 min interval = 10 min of unresponsiveness before marking unhealthy |

> [!IMPORTANT]
> Unhealthy status is **informational only**. Docker/Unraid will not auto-restart the container. It just shows a red dot vs green dot. Normal heavy operations (model loading, ControlNet preprocessing, image browser scanning) do **not** cause false positives because Gradio handles HTTP requests in separate threads.

## Operational Notes

### Automatic restart

> [!IMPORTANT]
> **Maintainer's choice.** On by default. A WebUI that crashes over and over keeps being restarted, with growing delays. Set `RESTART_ON_EXIT=0` to let the container stop instead.

The container automatically restarts the WebUI process if it exits, so you do not have to restart the container yourself.

**Why this matters:** in most WebUI containers, the WebUI *is* the container's main process. When it exits, the container stops. That happens after a crash, and also every time you click **Apply and restart UI** after installing an extension, because the WebUI shuts itself down expecting a launcher to start it again. You would then have to go to the Unraid Docker page and start the container by hand. Here, `start.sh` acts as that launcher: it notices the exit and starts the WebUI again within seconds.

- **Restart button** (in the WebUI, or after installing an extension): the WebUI exits cleanly (code 0). The container waits `RESTART_DELAY` seconds (default 5 s) then relaunches it.
- **Settings need attention** (exit code 78, for example an old `config.json`): the container exits instead of restarting, and the log explains the fix.
- **Crash** (non-zero exit): exponential backoff starting at `RESTART_DELAY`, doubling each attempt up to `RESTART_DELAY_MAX` (default 60 s).
- **Docker stop / Unraid stop container**: sends SIGTERM, which exits the container cleanly without restarting.

| Variable | Default | Description |
|---|---|---|
| `RESTART_ON_EXIT` | `1` | Set to `0` to disable the restart loop |
| `RESTART_DELAY` | `5` | Seconds to wait before a clean-exit restart |
| `RESTART_DELAY_MAX` | `60` | Maximum backoff delay for crash restarts |
| `RESTART_MAX_ATTEMPTS` | `0` | Max restart attempts; `0` = unlimited |

### General notes

- Host networking, public exposure, and relaxed runtime settings all change the risk profile.
- Models, extensions, and other third-party content should be treated as untrusted inputs.
- Only install extensions and models from trusted sources. Third-party code can compromise the security of your system.
- A healthy container only means the service responded on the expected port. It does **not** prove the application is safe or fully working.

## Troubleshooting

### The WebUI does not load
- Check the container logs. The container prints a pre-launch summary and annotates known harmless warnings inline, so look past those to find real errors.
- Confirm the port mapping is correct (Bridge mode) or that you are using the right IP (custom network mode).
- Confirm the container is still running.
- If the log mentions an unrecognized argument, remove that flag from **Extra Launch Flags** (`COMMANDLINE_ARGS`). Forge Neo stops on unknown flags.

### The WebUI loads but cannot generate
- You probably have no model yet. See [Getting Your First Model](#getting-your-first-model).

### Lobe Theme looks broken
[Lobe Theme](https://github.com/lobehub/sd-webui-lobe-theme) by LobeHub has layout bugs on Forge Neo. This image includes a small CSS-only built-in extension, `lobe-theme-fixes`, for these three:
- A giant white triangle on the VAE / Text Encoder dropdown.
- The Quick Settings panel going blank when you click that dropdown.
- Settings section names stacked one letter per line.

Its rules apply only while Lobe is loaded, so nothing changes if you don't use Lobe. To turn the fixes off, untick `lobe-theme-fixes` in **Extensions** > **Installed** and apply.

### The GPU is not being used
- Re-run the [GPU sanity check](#gpu-sanity-check).
- Confirm the container still has `--runtime=nvidia` in Extra Parameters.
- Confirm Unraid is providing GPU access to the container.
- Confirm the host NVIDIA driver/plugin is working.
- If the WebUI fails with a message like `PyTorch is not able to access any compute device (GPU)`, you can temporarily add `--skip-torch-cuda-test` to **Extra Launch Flags** (`COMMANDLINE_ARGS`) for troubleshooting. I do not recommend making that your long-term default, because it can hide a real GPU passthrough problem.
- If the startup sanity check reports a torch version mismatch, an extension replaced PyTorch. Delete `<data-path>/python-user` and restart.

### I am seeing permission errors
- Check that your mapped host folders are writable by the configured UID/GID.
- If `/data` ended up owned by root (e.g., after deleting and Docker recreating the host directory), the container self-heals this automatically. See below.
- If using `--read-only`, make sure required writable paths are explicitly mounted.

### Error: `Operation not permitted` in entrypoint (`chmod` or `setpriv`)
- If logs show messages like `chmod: changing permissions of '/data': Operation not permitted` or `setpriv: setresuid failed`, the host/runtime is denying metadata or UID/GID transitions.
- The container prints a short runtime diagnostic line with `NoNewPrivs`, `Seccomp`, and `CapEff` values to help identify this class of restriction.
- Typical causes: rootless/user-namespace remap behavior, no-new-privileges hardening, NFS root-squash exports, or share ACL/mount policy restrictions.
- Fix on host first, then restart:

```bash
chown nobody:users <data-path>
chmod 775 <data-path>
```

### The container fails to start after deleting `/data`

If you delete the host data directory (`<data-path>`), Docker may recreate it owned by `root` on next start.

**In most cases this is fully automatic.** The container entrypoint runs as root, detects the wrong ownership, corrects it, then drops to the unprivileged app user before startup continues. You should see a log line like:

```
[entrypoint] /data is owned by uid=0:gid=0, expected 99:100.
[entrypoint] Correcting ownership and permissions under /data...
[entrypoint] Repaired 42 files under /data. Continuing startup.
```

> [!NOTE]
> The auto-fix stops at folders you map in separately (for example the optional Models or Outputs directory). It never re-owns those; it warns instead. Earlier builds did re-own them; that was fixed on 2026-10-29.

**If the auto-fix fails** (NFS shares with root squash, unusual SELinux policies, or other host-side restrictions), correct ownership manually on the Unraid host and restart:

```bash
chown nobody:users <data-path>
chmod 775 <data-path>
```

### The container is unhealthy
- The healthcheck is deliberately generous. The container must be completely unresponsive for ~10 minutes (5 retries x 2 min interval) before Docker marks it unhealthy.
- Normal heavy operations (model loading, extension installs, image browser scanning) do **not** cause false positives.
- Unhealthy status is informational only. Docker/Unraid will **not** auto-restart the container.
- If you see unhealthy status, check the container logs for crash output.
- The WebUI always listens on 7860 inside the container (`--port` in Extra Launch Flags is removed), so the healthcheck always matches. To use another port on your server, change **WebUI** in the template.

## Environment Variables Reference

| Variable | Default | Description |
|---|---|---|
| `COMMANDLINE_ARGS` | *(empty)* | **Extra Launch Flags**: added after the launch options. See [`COMMANDLINE_ARGS`](#commandline_args) |
| `NEO_*` | see table | The launch options. See [Launch options](#launch-options) |
| `NVIDIA_VISIBLE_DEVICES` | `all` | Which GPUs the container gets: `all`, or one GPU's UUID (shown by the Unraid NVIDIA driver plugin, or `nvidia-smi -L`) |
| `NVIDIA_DRIVER_CAPABILITIES` | `compute,utility` | Which driver features the container gets. `compute` runs PyTorch; `utility` gives `nvidia-smi` |
| `WEBUI_AUTH_FILE` | `/config/auth/webui-auth.txt` | Path to the managed authentication credentials file |
| `API_AUTH_FILE_MODE` | `disabled` | Set to `mirror-webui-file` to copy WebUI creds to `--api-auth` when `--api` is enabled |
| `RESTART_ON_EXIT` | `1` | `1` = restart WebUI after any exit; `0` = exit container on WebUI stop |
| `RESTART_DELAY` | `5` | Seconds to wait before restarting after a clean exit |
| `RESTART_DELAY_MAX` | `60` | Backoff ceiling (seconds) for crash restarts |
| `RESTART_MAX_ATTEMPTS` | `0` | `0` = retry indefinitely; N = stop after N consecutive crash restarts |
| `WEBUI_TLS` | `auto` | `auto` = HTTPS with your certificate or a self-signed one; `off` = plain HTTP. See [HTTPS / TLS](#https--tls). |
| `WEBUI_TLS_HOSTNAMES` | *(unset)* | Extra hostnames or IPv4 addresses for the self-signed certificate. Recommended: FQDN first, then IP, comma-separated with no spaces (`myserver.example.com,192.168.1.10`) |
| `WEBUI_LOGIN_MAX_ATTEMPTS` | `5` | Failed logins per username before a lockout; `0` turns login protection off |
| `WEBUI_LOGIN_LOCKOUT_MINUTES` | `15` | How long a lockout lasts (also the window failures are counted in) |
| `PYTHONUSERBASE` | `/data/python-user` | Where packages installed by extensions go |
| `WEBUI_HOST_IP` | *(unset)* | Address shown in the `[READY]` log banner, and added to the self-signed certificate. Set it to your Unraid IP in bridge mode, where the container can't see it. It does not change where the WebUI listens. |
| `APP_UID` | `99` | User ID the WebUI runs as (Unraid's `nobody`). On first start, `/data` and `/config` are re-owned to this user (folders mapped in separately, such as an optional Models or Outputs directory, are not; see [Storage](#storage-and-permissions)). Must not be `0`. Values other than the default are not tested. |
| `APP_GID` | `100` | Group ID the WebUI runs as (Unraid's `users`). Same rules as `APP_UID`. |
| `UMASK` | *(unset)* | Override default umask for all file creation (e.g., `022`) |
| `NO_COLOR` | *(unset)* | Set to `1` to suppress ANSI color codes in container logs |
| `TERM` | *(unset)* | Set to `dumb` to suppress ANSI color codes (alternative to `NO_COLOR`) |

## Migration Notes

### A1111, Forge and Forge Neo: what changed

Three WebUIs share one family tree, and most guides online were written for the first two:

| WebUI | Who | What it is |
|---|---|---|
| **AUTOMATIC1111** (A1111) | AUTOMATIC1111 | The original Stable Diffusion WebUI. Stopped receiving updates in March 2026. |
| **Forge** | lllyasviel | A1111's interface on a rewritten model engine: faster, less VRAM, memory managed automatically. |
| **Forge Neo** | Haoming02 | Continues Forge: newer models (Flux, Qwen, Wan and more), Python 3.13, current PyTorch. Removed many old A1111 features and flags. This container runs Forge Neo. |

So a guide that says "add `--xformers --opt-sdp-attention --medvram`" is written for A1111 and doesn't apply here. Forge Neo **stops at startup on any flag it doesn't know**, so this container removes the dropped flags from **Extra Launch Flags** and logs what to use instead.

**What you no longer need to set:**

- **Attention (`--xformers`, `--opt-sdp-attention` and the other `--opt-*` flags).** *Attention* is the step that links your prompt to the image, and the slowest part of generation. A1111 made you pick a method with a flag. Forge Neo picks one on its own, in this order: SageAttention, FlashAttention, xformers, then PyTorch's built-in attention. Nothing extra is installed in this image, so it uses PyTorch's built-in one, which is exactly what `--opt-sdp-attention` selected in A1111. Your log shows `Using PyTorch Cross Attention`. In Forge Neo, `--xformers` only **installs** the xformers package (it's the **Attention package** option here); Neo's own advice is that PyTorch's built-in attention "is usually as fast, and also more stable".
- **Memory (`--medvram`, `--medvram-sdxl`, `--lowram`).** Forge and Neo move model parts in and out of VRAM on their own. If you still run out of memory, use the **VRAM mode** option (`lowvram`).
- **Precision (`--no-half`, `--no-half-vae`, `--precision full`, `--upcast-sampling`).** Neo picks half precision where the GPU supports it and runs the VAE in bf16, which avoids the black images `--no-half-vae` used to fix. Use the **Precision** and **VAE precision** options only to force something.

**Features Forge Neo removed:** hypernetworks, the Train tab, the CLIP and DeepBooru interrogators, and the old split/sub-quadratic attention methods. Hypernetwork files no longer load.

**Folder flags that were renamed:** Neo uses plural names that can be given more than once: `--ckpt-dirs`, `--vae-dirs`, `--text-encoder-dirs`, `--lora-dirs`. The old singular names (`--ckpt-dir`, `--vae-dir`, `--text-encoder-dir`, `--lora-dir`) still work. A1111's `--ckpt` (one checkpoint file) does **not**: Neo would read it as a folder, so it is removed; put the file in `models/Stable-diffusion` instead.

<details>
<summary><strong>Every dropped flag and what replaced it</strong> (click to expand)</summary>

**From AUTOMATIC1111:**

| Flag | Instead |
|---|---|
| `--opt-sdp-attention`, `--opt-sdp-no-mem-attention`, `--opt-split-attention`, `--opt-split-attention-v1`, `--opt-split-attention-invokeai`, `--opt-sub-quad-attention`, `--sub-quad-q-chunk-size`, `--sub-quad-kv-chunk-size`, `--sub-quad-chunk-threshold`, `--disable-opt-split-attention` | Nothing. Neo picks attention on its own |
| `--force-enable-xformers`, `--xformers-flash-attention` | **Attention package** option (xformers or flash) |
| `--medvram`, `--medvram-sdxl`, `--lowram` | Nothing. **VRAM mode** only if you run out of memory |
| `--no-half`, `--precision full` | **Precision** option (`fp32`) |
| `--no-half-vae` | Nothing usually; **VAE precision** (`fp32`) if you still get black images |
| `--upcast-sampling` | Nothing. Neo handles it |
| `--use-cpu` | **VAE on CPU** / **Text encoder on CPU** options (this image is for NVIDIA GPUs) |
| `--use-ipex` | Not supported (Intel GPUs) |
| `--ckpt` | Put the file in `models/Stable-diffusion` |
| `--config` | Nothing. Neo detects the model type |
| `--models-dir` | **Data Directory** or **Models Directory** path in the template |
| `--gfpgan-dir`, `--gfpgan-model` | `--gfpgan-models-path` |
| `--bsrgan-models-path`, `--realesrgan-models-path`, `--dat-models-path` | All upscalers go in `models/ESRGAN` (`--esrgan-models-path`) |
| `--lyco-dir-backcompat` | LyCORIS files go in `models/Lora` |
| `--hypernetwork-dir`, `--textual-inversion-templates-dir`, `--clip-models-path`, `--do-not-download-clip` | Features removed (hypernetworks, training, interrogator) |
| `--no-download-sd-model` | Nothing. Neo never downloads a model on its own |
| `--disable-safe-unpickle` | Nothing. Neo always loads checkpoints safely |
| `--allow-code`, `--opt-channelslast`, `--disable-nan-check`, `--skip-load-model-at-start`, `--disable-model-loading-ram-optimization`, `--no-progressbar-hiding`, `--test-server` | No replacement |
| `--update-check` | The image is updated as a whole; Unraid shows new versions |
| `--always-batch-cond-uncond`, `--deepdanbooru`, `--enable-console-prompts`, `--gradio-img2img-tool`, `--gradio-inpaint-tool`, `--gradio-queue`, `--max-batch-count`, `--show-negative-prompt`, `--unload-gfpgan` | Already did nothing in A1111 |

**From the original Forge:**

| Flag | Instead |
|---|---|
| `--always-gpu`, `--always-high-vram`, `--always-low-vram`, `--always-no-vram` | **VRAM mode** option (`gpu-only`, `highvram`, `lowvram`, `novram`) |
| `--always-normal-vram` | Nothing. `normal` is the default |
| `--always-offload-from-vram` | Closest: **Disable smart memory** option |
| `--always-cpu`, `--disable-ipex-hijack` | Not supported (this image is for NVIDIA GPUs) |
| `--all-in-fp16`, `--all-in-fp32` | **Precision** option |
| `--unet-in-bf16`, `--unet-in-fp16`, `--unet-in-fp8-e4m3fn`, `--unet-in-fp8-e5m2` | **Diffusion model precision** option |
| `--vae-in-bf16`, `--vae-in-fp16`, `--vae-in-fp32` | **VAE precision** option |
| `--vae-in-cpu` | **VAE on CPU** option |
| `--clip-in-fp16`, `--clip-in-fp32`, `--clip-in-fp8-e4m3fn`, `--clip-in-fp8-e5m2` | **Text encoder precision** option |
| `--attention-pytorch`, `--attention-split`, `--attention-quad` | Nothing. Neo picks attention on its own |
| `--disable-attention-upcast` | No replacement (`--force-upcast-attention` does the opposite) |
| `--pytorch-deterministic` | `--deterministic` |
| `--skip-google-blockly` | No replacement |

Compared against AUTOMATIC1111 v1.10.1, Forge's `main` branch and Forge Neo 2.31.

</details>

### Coming from the old A1111 image

This is a new project. The old AUTOMATIC1111 container ([aegisnir/A1111-unraid](https://github.com/aegisnir/A1111-unraid)) and its image stay where they are, so existing installs keep working. To switch, add this template as a new container. Your models in `/data` work as they are.

- **Settings:** if you point this container at the old appdata folder, it renames `/config/a1111` to `/config/webui` on first start. A1111 settings are not compatible with Forge Neo, so the container then backs up `config.json` and `ui-config.json` (`*.pre-neo-<date>.bak`) and starts with defaults. The log lists the backup files.
- **Outputs:** Neo saves to `/data/output` (A1111 used `/data/outputs`). Your old images stay where they are. To keep using the old folder, set it in **Settings → Paths for Saving**.
- **Old Python files:** `/data/venv` and `/data/repositories` are no longer used. The container leaves them alone. Delete them to free space.
- **Extensions:** many A1111 extensions do not work on Neo. Check each one for a Neo version.
- **Flags:** `--enable-insecure-extension-access` is now a default (the old container had extension installs off). `--xformers` is no longer a default and no longer needed (see [what changed](#a1111-forge-and-forge-neo-what-changed)). Launch flags are now [options](#launch-options); your old Extra Args value keeps working. A1111 flags that Forge Neo dropped are removed automatically, with a log line for each.

### Coming from another Forge Neo container

Your `config.json` already has Neo's version marker, so settings carry over. The entrypoint changes `/data` ownership to `99:100` on first start. If the old container ran as another user, test with a **copy** of the data first, because the old container may not be able to write to it afterwards. To keep the old owner instead, set `APP_UID` and `APP_GID` to match it before the first start.

### Extension management is on by default

> [!IMPORTANT]
> **Maintainer's choice.** I install extensions from the WebUI, so it is on. The trade-off and how to turn it off are below.

The WebUI normally blocks installing extensions from its Extensions tab when it is reachable over the network (`--listen`). This container turns that block **off** by default with `--enable-insecure-extension-access`, because installing extensions from the WebUI is how most people use it. (The old A1111 container had it off.)

> [!WARNING]
> With it on, **anyone who can log in can install an extension from any git URL, and that extension runs its own code inside the container** on every start. Protect your login: change the default password, keep the WebUI off the internet, and use HTTPS.

**How to turn it off:** set **Install extensions from the WebUI** (`NEO_EXTENSION_ACCESS`) to `false`. The Extensions tab then only shows what is installed.

**Installing without the WebUI:** clone an extension into `<data-path>/extensions/` from the Unraid terminal, then restart the container. This works with the flag on or off.

## Advanced Topics

### Upstream version pinning

The image pins one Forge Neo release, set at build time by two build arguments in the `Dockerfile`:

- `WEBUI_TAG`: the release tag (for example `2.31`)
- `WEBUI_REF`: that release's commit SHA, so a moved tag cannot change what gets built

Only release tags are used, never the daily commits between releases. A scheduled GitHub Action checks for new Neo releases every day and opens a pull request that bumps both values. Merging it builds and publishes a new `:dev` image.

To build a different release yourself:

```bash
docker build --build-arg WEBUI_TAG=<tag> --build-arg WEBUI_REF=<commit-sha> -t sd-webui-forge-neo-unraid:local .
```

### Build with the original Gradio 4.40.0

If Gradio 4.44.1 breaks something for you, you can build your own image with Forge Neo's original Gradio 4.40.0. This brings back the 5 vulnerabilities that 4.44.1 fixes (see [Known security issues](#known-security-issues)). You need a machine with Docker and about 30 GB of free space; the Unraid terminal works.

1. Download this repository and go into it:
   ```bash
   git clone https://github.com/aegisnir/sd-webui-forge-neo-unraid.git
   cd sd-webui-forge-neo-unraid
   ```
2. Build the image with the older Gradio. This takes a while and downloads several GB:
   ```bash
   docker build --build-arg GRADIO_VERSION=4.40.0 -t sd-webui-forge-neo-unraid:gradio-4.40.0 .
   ```
3. In Unraid, edit the container and set **Repository** to `sd-webui-forge-neo-unraid:gradio-4.40.0`, then **Apply**.

Unraid's "update available" check does not work for an image you built yourself; rebuild it to update.

### Image tags

Two channels are published:

- `ghcr.io/aegisnir/sd-webui-forge-neo-unraid:latest`: stable, built from the `main` branch. The Community Applications template uses it by default.  That template lives in [aegisnir/unraid-templates](https://github.com/aegisnir/unraid-templates), not in this repository.
- `ghcr.io/aegisnir/sd-webui-forge-neo-unraid:dev`: testing, built from the `dev` branch on every change. It may break.

To switch an installed container between them, edit the container and change the tag at the end of **Repository**.

Images are built by GitHub Actions. Every build is pushed as `:sha-<commit>`, scanned with Trivy, and only then published under its channel tag (`:dev`, `:latest`, or `:vX.Y.Z`). The `:sha-` tags stay available as rollback points. A `:sha-` tag can be pulled before its scan finishes, and a build that fails the scan keeps its `:sha-` tag, so use the channel tags unless you are rolling back to a build you know passed.

For local builds, change the repository to `sd-webui-forge-neo-unraid:local`.

### How updates are published

Updates only appear in Unraid when something in the image actually changed. This follows the method [linuxserver.io](https://www.linuxserver.io/) uses.

- **Every night at 4 AM Eastern** a GitHub workflow rebuilds each channel (`dev` for `:dev`, `main` for `:latest`) with today's Ubuntu security updates (and, once a month, fresh Python packages), then lists every package inside it. It compares that list with the channel's file on the `dev` branch: [`package_versions.dev.txt`](https://github.com/aegisnir/sd-webui-forge-neo-unraid/blob/dev/package_versions.dev.txt) or [`package_versions.latest.txt`](https://github.com/aegisnir/sd-webui-forge-neo-unraid/blob/dev/package_versions.latest.txt).
- **If a channel's list changed**, it saves the new list (so the commit shows exactly which packages changed), then builds, scans and publishes that channel's tag as usual. Each channel is checked and published on its own.
- **If nothing changed**, nothing is published, and Unraid shows no update.
- Code changes and new Forge Neo releases are published when they are merged, as before.

**Downloads stay small.** Builds reuse unchanged layers from a build cache (a `:buildcache` tag in the same package; you never pull it). Docker on your server only reuses a layer when every layer *under* it is unchanged too, so the image is stacked from least to most often changing: the CUDA base, then Python and PyTorch (about 3.8 GB, split into 10 layers of roughly 400 MB), then Forge Neo, then the Ubuntu security updates (about 300 MB), then this project's scripts. An Ubuntu security update therefore downloads only the top layers, not the PyTorch layers. The split exists because one 3.8 GB download is fragile on a slow or unstable connection: a dropped connection retries one ~400 MB piece instead of the whole thing, and Docker downloads several pieces at once. The big layer is downloaded again when PyTorch or a pinned package version changes, and at most about once a month otherwise, because the monthly Python refresh rebuilds that layer even when no package changed (the first update published after the 1st of a month carries it).

**One GitHub quirk:** GitHub turns off scheduled workflows after 60 days without repository activity. The nightly check therefore commits a small "checked" update to each package list once a month even when nothing changed.

### Maintenance

This image will likely need occasional rebuilds to pick up upstream changes and dependency updates. At a minimum, keep an eye on:

- Upstream Forge Neo releases (a pull request opens automatically)
- Unraid updates
- NVIDIA driver/toolkit changes
- Any extensions or models you add yourself

The image pins `torch` and `torchvision` to the versions Forge Neo itself installs, and `gradio` one step newer (see [Known security issues](#known-security-issues)). When Neo changes them in a release, update the matching build arguments in the same pull request.

---

## Quick Reference

| Item | Value |
|---|---|
| **Default WebUI URL** | `https://<unraid-ip>:7860` (self-signed certificate) |
| **First login** | `admin`, random password from the first-launch log |
| **Auth file (host)** | `/mnt/user/appdata/SD-WebUI-Forge-Neo-Unraid/auth/webui-auth.txt` |
| **Models directory (host)** | `<data-path>/models/Stable-diffusion/` |
| **Outputs directory (host)** | `<data-path>/output/` |
| **Config directory (host)** | `/mnt/user/appdata/SD-WebUI-Forge-Neo-Unraid/` |
| **Data directory (host)** | `<data-path>` (template default `/mnt/user/ai/data/`) |
| **Container UID/GID** | `99` / `100` (`nobody` / `users`) |
| **Minimum driver** | ≥ 580 (CUDA 13.0 requirement) |
| **Start time** | Usually 1–2 minutes (no downloads at startup) |
| **GPU check command** | `docker run --rm --gpus all nvidia/cuda:13.0.2-runtime-ubuntu22.04 nvidia-smi` |

---

## Licensing and Third-Party Notices

This repository is licensed under AGPL-3.0 (see `LICENSE`), consistent with the upstream Forge Neo license.

For third-party license details, see:

- `THIRD_PARTY_NOTICES.md`
- `LICENSES/AGPL-3.0.txt`

If you distribute images or artifacts that include AGPL-covered components, include corresponding source and license notices for those components.

## Disclaimer

This repository is shared as-is.

I am trying to make it useful and reasonably security-conscious, but I am learning as I go and I will make mistakes. Nothing here should be treated as a guarantee of security, stability, or suitability for your environment. Please validate everything against your own needs, threat model, and risk tolerance.
