# Kintool

Toolkit for Kintone JavaScript customization that bundles a unified API, UI components, and REST API client helpers into one library.

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [API](#api)
- [Configuration](#configuration)

## Installation

### Kintone (Recommended)

1. Download `kintool.iife.min.js` from [GitHub Releases](https://github.com/fathulfahmy/kintool/releases).
2. Open **JavaScript and CSS Customization** in the Kintone app settings.
3. Click **Upload JavaScript for PC** (or **Upload JavaScript for Mobile**) and upload the file.
4. Add your customization script after it and use the global `kintool`.

### Alternatives

#### npm

```bash
npm install kintool
```

#### unpkg

```html
<script src="https://unpkg.com/kintool@1/dist/kintool.iife.min.js"></script>
```

#### jsDelivr

```html
<script src="https://cdn.jsdelivr.net/npm/kintool@1/dist/kintool.iife.min.js"></script>
```

#### Source

```bash
git clone https://github.com/fathulfahmy/kintool.git
cd kintool
npm install
npm run build
```

## Quick Start

```js
import kintool from "kintool";

const handler = async (event) => {
  // REST API
  const { records } = await kintool.api.record.getRecords({
    app: kintone.app.getId(),
    query: 'Status in ("Active")',
  });

  // UI Component
  const dropdown = new kintool.ui.Dropdown({
    label: "Name",
    items: records.map((record) => record.Name.value),
  });
  kintool.app.record.getSpaceElement("Name_Space").appendChild(dropdown);

  // Kintone API
  console.log(kintool.isMobileApp);
  console.log(kintool.app);
  console.log(kintool.space);
  console.log(kintool.portal);

  return event;
};

(async () => {
  await kintool.init();

  // Events
  kintool.events.on("app.record.create.show", handler);
  kintool.events.off("app.record.create.show", handler);
})();
```

Call `kintool.init()` before using the API. It detects the desktop or mobile Kintone environment.

## API

### REST API

```js
await kintool.init();

const { records } = await kintool.api.record.getRecords({
  app: kintool.app.getId(),
  query: 'Status in ("Active")',
});

await kintool.api.record.updateRecord({
  app: kintool.app.getId(),
  id: records[0].$id.value,
  record: {
    Status: { value: "Done" },
  },
});
```

### UI Component

```js
await kintool.init();

const button = new kintool.ui.Button({
  text: "Click",
  type: "submit",
});
kintool.app.record.getSpaceElement("Button_Space").appendChild(button);
```

### Kintone API

```js
await kintool.init();

const handler = (event) => {
  console.log(kintool.isMobileApp);
  return event;
};

kintool.events.on("app.record.index.show", handler);
kintool.events.off("app.record.index.show", handler);

const space = kintool.app.record.getSpaceElement("Name_Space");
```

### API List

| API                                   | Description                                                                                                                 |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `kintool.init(config)`                | Initializes kintool and detects the desktop or mobile environment. Optional configuration is passed to the REST API client. |
| `kintool.events.on(events, handler)`  | Registers handler(s) for event(s); prefixes `mobile.` in the mobile app.                                                    |
| `kintool.events.off(events, handler)` | Unregisters handler(s) for event(s); prefixes `mobile.` in the mobile app.                                                  |
| `kintool.app`                         | Returns `kintone.app` or `kintone.mobile.app`.                                                                              |
| `kintool.space`                       | Returns `kintone.space` or `kintone.mobile.space`.                                                                          |
| `kintool.portal`                      | Returns `kintone.portal` or `kintone.mobile.portal`.                                                                        |
| `kintool.api`                         | Returns the `KintoneRestAPIClient` instance.                                                                                |
| `kintool.ui`                          | Returns the Kintone UI Component module.                                                                                    |
| `kintool.isMobileApp`                 | Returns `true` when running in the mobile app.                                                                              |
| `kintool.api.<method>`                | Kintone REST API Client methods.                                                                                            |
| `kintool.ui.<component>`              | Kintone UI Component components.                                                                                            |
| `kintool.app.<method>`                | Kintone JavaScript API methods.                                                                                             |
| `kintool.space.<method>`              | Kintone JavaScript API methods.                                                                                             |
| `kintool.portal.<method>`             | Kintone JavaScript API methods.                                                                                             |

### References

See [Kintone REST API Client References](https://github.com/kintone/js-sdk/tree/main/packages/rest-api-client#references), [Kintone UI Component Docs](https://ui-component.kintone.dev/), and [Kintone JavaScript API Docs](https://kintone.dev/en/docs/kintone/js-api/) for full API list.

## Configuration

```js
await kintool.init({
  api: {
    baseUrl: "https://example.kintone.com",
  },
});
```

See [Kintone REST API Client Parameters](https://github.com/kintone/js-sdk/tree/main/packages/rest-api-client#parameters-for-kintonerestapiclient).

## Communication

[GitHub Discussions](https://github.com/fathulfahmy/kintool/discussions) and [LinkedIn](https://www.linkedin.com/in/fathulfahmy) are available.

## Contributing

Contributions Welcome! You can contribute in the following ways.

- Create an Issue - [Propose a new feature](https://github.com/fathulfahmy/kintool/issues/new?template=feature-request.yml). [Report a bug](https://github.com/fathulfahmy/kintool/issues/new?template=bug-report.yml).
- Share - Share your thoughts on blog, social media, and others.
- Sponsor - Support the maintainers through GitHub Sponsors: [@fathulfahmy](https://github.com/sponsors/fathulfahmy).

For more details, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contributors

Thanks to [all contributors](https://github.com/fathulfahmy/kintool/graphs/contributors)!

## Authors

[Fathul Fahmy](https://github.com/fathulfahmy)

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.
