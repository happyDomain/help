---
date: 2025-06-15T11:38:46+02:00
title: Plugins
author: nemunaire
type: chapter
weight: 40
---

Plugins are external pieces of code (shared libraries loaded at startup) that extend HappyDomain's functionality without recompiling the server. An operator simply drops a `.so` file into a configured directory, and HappyDomain picks it up automatically on the next start.

This requires a **plugin-capable build** of HappyDomain: the default binaries and container image are statically compiled and silently ignore plugin directories. Look for a binary or a container tag suffixed with `-cgo`, available on the platforms where Go supports plugins (Linux, and a few others).

{{% pages %}}
