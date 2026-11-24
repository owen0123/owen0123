# BizTracker

I built BizTracker as a web and Android demo for exploring business partnerships. A user chooses two company profiles, reads the reasons behind a suggested match and tests assumptions in a financial scenario. The demo uses sample company data.

## The comparison workflow

A match report shows where two companies serve the same customer segments and regions, and where one company’s capabilities meet the other’s needs. A user can then examine project risks and change financial inputs to compare possible outcomes.

## Web, Android and the assistant

I built the interface in JavaScript with Vite and packaged it for Android with Capacitor. The assistant handles navigation requests locally. Requests that need a language model go through a Cloudflare Worker, which applies rate limits and caches responses. The project’s automated tests cover the matching logic, demo workflows and assistant behavior.

**Built with** JavaScript, Vite, Capacitor and Cloudflare Workers.
