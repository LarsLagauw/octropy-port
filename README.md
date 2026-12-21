# Octropy Port — Catalog & Update Hub

Public directory and GitHub Pages update feed for **Octropy Port**: open-source desktop apps and games re-architected to run on top of **Octropy**.

- **Catalog page (GitHub Pages):** `https://larslagauw.github.io/octropy-port/`
- **App update feeds:** `https://larslagauw.github.io/octropy-port/updates/<app>.json`

## Architecture Principles

1. **Open-source apps, closed-source Octropy:** Each Octropy Port app lives in its own permissive (`MIT OR Apache-2.0`) repository and never commits closed-source Octropy internals. Published releases bundle Octropy at build/packaging time.
2. **Strict app-level data isolation:** Every app runs with its **own separate Octropy app ID, device keys, storage folder, and friend store**. Apps never share or read each other's data (including Neptunion) unless *both* apps explicitly opt in and build a dedicated cross-app tunnel.
3. **One shared machine lead:** Apps on the same computer share only public social-cloud duties (carrying, stranger holding, DHT) through Octropy's machine-lead election — zero keys or app data cross between processes.
4. **Static GitHub Pages auto-updates:** Apps check `updates/<app>.json` over HTTPS (no GitHub API rate limits), verify SHA-256 checksums, and support optional Ed25519 manifest signatures.

## Apps

| App | Octropy App ID | Repo | Status | Targets |
|---|---|---|---|---|
| **OctropyCraft** | `com.octropy.port.octropycraft` | [LarsLagauw/octropycraft](https://github.com/LarsLagauw/octropycraft) | Prototype (`v0.1.0`) | macOS ARM64, Windows x86_64 |
