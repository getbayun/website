# getbayun.com

The website of [Bayun](https://github.com/getbayun/bayun), a self-hosted library server for comics, ebooks and audiobooks. For now it is a single placeholder page.

## Preview

Open `index.html` in a browser. There is no build step.

## Rules

- Plain semantic HTML that works without JavaScript.
- No analytics, cookies or requests to other servers.
- WCAG 2.2 AA is a requirement ([ADR-0063](https://github.com/getbayun/adr/blob/main/decisions/0063-accessibility.md)).

## Mihon

People add `https://getbayun.com/mihon/index.json` in Mihon to get [our extension](https://github.com/getbayun/mihon). Never move `mihon/index.json` and never change its `signingKey`, or their extensions stop updating ([ADR-0079](https://github.com/getbayun/adr/blob/main/decisions/0079-publishing-the-mihon-extension.md)). New releases don't touch it.

Bayun Dev, the app with early versions, reads `https://getbayun.com/app/dev.json` in the same way ([ADR-0094](https://github.com/getbayun/adr/blob/main/decisions/0094-bayun-dev.md)). Never move `app/dev.json` either.

## App

The Bayun app reads `https://getbayun.com/app/index.json` to find its latest version. Never move `app/index.json`, or installed apps stop finding updates ([ADR-0088](https://github.com/getbayun/adr/blob/main/decisions/0088-app-releases-and-updates.md)). New releases don't touch it.

Bayun Dev, the app with early versions, reads `https://getbayun.com/app/dev.json` in the same way ([ADR-0094](https://github.com/getbayun/adr/blob/main/decisions/0094-bayun-dev.md)). Never move `app/dev.json` either.

## License

Not chosen yet. The name and logo have their own rules, see [LICENSING.md](https://github.com/getbayun/bayun/blob/main/LICENSING.md). The font in `assets/` is licensed under the [SIL OFL 1.1](assets/OFL-Sofia-Sans.txt).
