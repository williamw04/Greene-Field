# ADR: Headless False with Anti-Detection

## Context
Playwright launches with `headless: false` despite being a scraper.

## Decision
Use `headless: false` with `--disable-blink-features=AutomationControlled` and `navigator.webdriver` override.

## Why
[NEEDS HUMAN INPUT - reason not documented in code]

Observed behavior: TikTok detects headless browsers; using headed mode with stealth flags avoids detection.