# 🧯 ARA 5607 · Chronicler · Fire Prevention

[![CI](https://github.com/allyxzs/ara5607/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5607/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5607/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5607/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5607/)

## About
A local-first, trilingual safety agent for **Fire Prevention** in the **Chronicler** role. Run the day: timeline, welcome and plan B.

- 🧯 Getting started with Fire Prevention
- 🧯 Fire Prevention routine
- 🧯 Common Fire Prevention mistakes
- 🧯 Fire Prevention review

## Screenshot
![ARA 5607 screenshot](docs/screenshot.png)

## Demo
![ARA 5607 demo](docs/demo.gif)

## How to use
Open the live page, pick English, Português or Español (your choice is saved), and use the tools on the page. Your entries are saved automatically in this browser.

## Privacy & limits
Everything runs locally: data stays in your browser (localStorage), with no accounts and no tracking. General educational guidance only: it does not replace emergency services or official authorities. In an emergency, call your local emergency number.

## Development
Crystal is the primary language: the tested core lives in `src/ara5607.cr` with specs in `spec/ara5607_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
