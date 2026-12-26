# Cogniflex browser extension

[![Release](https://img.shields.io/github/v/release/cogniflex-ai/extension)](https://github.com/cogniflex-ai/extension/releases/latest)
[![License](https://img.shields.io/github/license/cogniflex-ai/extension)](LICENSE)
![Chrome MV3](https://img.shields.io/badge/Chrome-MV3-4285F4?logo=googlechrome&logoColor=white)

A Chrome extension that finds and analyses AI-generated content on the pages you open in real-time. 

## Installation

1. Download the latest archive from [releases](https://github.com/cogniflex-ai/extension/releases/latest).
2. Unpack it to a local folder.
3. Open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked**, and select the unpacked folder.

## What it does

### On the page

With detection switched on in the popup, the extension picks up text blocks longer than the configured minimum 
and images, sends them for analysis and outlines them by verdict. Hover over an outlined element to see the 
confidence. New content is picked up as the page changes.

### In the popup

Paste text or drop an image to analyze it on its own.

## Settings

| Setting | Default |
|---|---|
| Language | Browser language (English or Russian) |
| Minimum text length | 1000 characters, at least 100 |
| Server address | `https://cogniflex.nikdor.xyz` |

To use a local server, set the address to `http://127.0.0.1:8080`.

## Permissions

- **Access to all sites** - to find and outline content on any page you open, and to download its images for analysis
- **Storage** - to remember your settings
- **Active tab and scripting** - to work with the current page

Content goes only to the server from the settings. Nothing is analyzed on the page while detection is off.

## Development

You need Node 24 and yarn 1.

```bash
yarn install
yarn start        # development build with live reload
```

Open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and select `dist/`.

```bash
yarn build        # production build in dist/ and a zip in release/
yarn lint
yarn format:check
yarn ts:check
```

To build with another default server, set `VITE_API_BASE_URL` in `.env` (template: `.env.example`).

