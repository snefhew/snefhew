# Web development, music software and design

[CrateDrop](https://www.cratedrop.app/) for record discovery, [Axon](https://snefhew.github.io/axon/werk/) for client projects and Dead Devices for audio effects.

## CrateDrop

[Try CrateDrop](https://www.cratedrop.app/) · [Engineering case study](https://github.com/snefhew/cratedrop/blob/main/engineering.md) · [Python data pipeline and CSVs](https://github.com/snefhew/cratedrop-open-data)

CrateDrop helps producers and collectors dig through records by style, country and year. The app uses Next.js, React, TypeScript, Cloudflare Workers, D1 and PostgreSQL. The architecture notes explain how the app caches public pages and schedules background work.

The open data project groups Discogs releases by style, country, label and year. The November 2026 dataset covers 3,662,868 releases with at least one linked YouTube video.

## Paid client work through [Axon](https://snefhew.github.io/axon/)

- **[Le Grand Service](https://legrandservice.nl/)** — A Dutch and English taxi website. The [JavaScript booking flow](https://github.com/snefhew/legrandtaxi) combines address suggestions, route distance and travel time to estimate a fare before opening a WhatsApp request.
- **[Mentink op Maat](https://mentinkopmaat.nl/)** — An accounting website for freelancers and small businesses. A Python script turns Markdown into service pages and an article directory, and updates the sitemap.

## In development

**Dead Devices** is a collection of audio effects that recreate the sound of older devices. The plugins share a C++20 audio engine. Keeping the signal processing separate from the JUCE plugin layer makes it possible to test the sound without opening a DAW.

## Standalone examples

These small AI-assisted examples include runnable tests and use no private product code.

- [TypeScript fare calculator](https://github.com/snefhew/route-pricing-engine) with integer pricing and missing travel times
- [Python music data API](https://github.com/snefhew/music-data-api) with SQLite, CSV imports and Docker
- [C++ audio lab](https://github.com/snefhew/audio-dsp-lab) with measured frequency response at three sample rates
