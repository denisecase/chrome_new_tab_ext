# Semester New Tab Chrome Extension

[![Manifest V3](https://img.shields.io/badge/Chrome%20Extension-Manifest%20V3-blue)](./manifest.json)
[![Permissions: none](https://img.shields.io/badge/permissions-none-brightgreen)](./manifest.json)
[![MIT](https://img.shields.io/badge/license-see%20LICENSE-yellow.svg)](./LICENSE)
[![SIGCSE 2018 DOI](https://img.shields.io/badge/DOI-10.1145%2F3159450.3162362-blue)](https://doi.org/10.1145/3159450.3162362)
[![Check Links](https://github.com/denisecase/chrome_new_tab_ext/actions/workflows/links.yml/badge.svg)](https://github.com/denisecase/chrome_new_tab_ext/actions/workflows/links.yml)
[![SBOM](https://github.com/denisecase/chrome_new_tab_ext/actions/workflows/sbom.yml/badge.svg)](https://github.com/denisecase/chrome_new_tab_ext/actions/workflows/sbom.yml)

> Customized Chrome 'New Tab' Extension, which can be updated to reflect current links each semester

Extensions are small browser add-ons that add new and useful features to Chrome.

This one replaces the new tab page with a clock, a greeting, and frequently-used links.
It's built with plain HTML, CSS, and JavaScript, and is ready to customize.

## Customization

Open the folder in an editor such as [VS Code](https://code.visualstudio.com/).
Save your changes, then open a new tab to see them.

| Item           | File            | Change                                                  |
| -------------- | --------------- | ------------------------------------------------------- |
| Links          | `tab.html`      | Edit the `<a>` elements in the `links` section          |
| Heading        | `tab.html`      | Edit the text in the `<header>` element                 |
| Logo           | `tab.html`      | Add an image to `images`, then edit the `<img>` element |
| Greeting       | `tab.js`        | Edit the `GetGreeting` function                         |
| Colors         | `tab.css`       | Edit `background-color` and `color`                     |
| Extension name | `manifest.json` | Edit `name`, then reload the extension                  |

Each link has an address and a label:

```html
<a href="https://www.example.com/">Label</a>
```

## Files

- `manifest.json` - extension name, version, icons, and settings
- `tab.html` - page content and links
- `tab.css` - page appearance
- `tab.js` - clock and greeting
- `images` - logo, icons, and screenshot

## Privacy

The extension requests no permissions, collects no data,
and makes no network requests of its own.

## SIGCSE 2018 Workshop

[302: Chrome Home: Six Fun Activities Introducing Basic Web Programming Techniques](https://sigcse2018.sigcse.org/attendees/workshops.html)

- Denise M. Case and Douglas Hawley
- Northwest Missouri State University
- Friday, February 23, 2018 7:00 pm - 10:00 pm, Room: 302

## References & Links

- [Bing Image URL](http://www.bing.com/HPImageArchive.aspx?format=js&idx=0&n=1)
- [Stack Overflow Question](https://stackoverflow.com/questions/10639914/is-there-a-way-to-get-bings-photo-of-the-day/45472526#45472526)
- [Clock](https://www.ricocheting.com/code/javascript/html-generator/date-time-clock)
- [Favicon Generator](https://www.favicon-generator.org/)
- [Custom Web Launcher: Repo](https://github.com/denisecase/custom-web-launcher/)
- [Custom Web Launcher: Google Store](https://chromewebstore.google.com/detail/custom-web-launcher/hmlhpnmgaidfdbhkcmnhbhejfficmdgc)

## Start Editing

- Go to <https://github.com/denisecase/chrome_new_tab_ext>.
- Fork the repository into your account in the cloud.
- Clone your repo down to your local machine.
- Right-click in your new "chrome_new_tab_ext" folder and select "Open With Code"

## Changelog

[CHANGELOG.md](./CHANGELOG.md)

## Citation

[CITATION.cff](./CITATION.cff)

## License

[MIT](./LICENSE)
