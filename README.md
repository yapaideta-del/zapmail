# ZapMail

ZapMail is a free, receive-only temporary email inbox that runs in the browser. Open `index.html` and a disposable address is created instantly — no account, no key, and no payment.

## Features

- Instant disposable inbox in the browser
- One-tap copy for the address and for OTP codes found in messages
- Custom address name with a live domain list
- Auto-refreshing inbox and a message reader
- Honest limits built in: receive-only, not for banking or password recovery

## How it works

ZapMail is a single self-contained HTML file. It talks to the public mail.tm API (`https://api.mail.tm`) to create a temporary account, obtain a token, list domains, and poll for incoming messages. No ZapMail server stores your mail.

## Run it

Open `index.html` in any modern browser, or serve the folder with any static host (for example GitHub Pages).

## Maintainer

Azhar Lashari — primary maintainer.

## License

MIT — see `LICENSE`.
