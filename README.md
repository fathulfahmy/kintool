# Kintool

Toolkit for Kintone JavaScript customization that bundles a unified API, UI components, and REST API client helpers into one library.

## Quick Start

```bash
npm install kintool
```

## Usage

```js
import kintool from "kintool";

const handler = async (event) => {
  // Use the REST API client.
  const { records } = await kintool.api.record.getRecords({
    app: kintone.app.getId(),
    query: 'Status in ("Active")',
  });

  // Use the UI Component module.
  const dropdown = new kintool.ui.Dropdown({
    label: "Name",
    items: records.map((record) => record.Name.value),
  });
  kintool.app.record.getSpaceElement("Name_Space").appendChild(dropdown);

  // Access the current environment's Kintone API.
  console.log(kintool.isMobileApp);
  console.log(kintool.app);
  console.log(kintool.space);
  console.log(kintool.portal);

  return event;
};

(async () => {
  await kintool.init();

  // Register and unregister event handlers.
  kintool.events.on("app.record.create.show", handler);
  kintool.events.off("app.record.create.show", handler);
})();
```

Call `kintool.init()` before using the API. It detects the desktop or mobile Kintone environment.

## API

| API | Description |
| --- | --- |
| `kintool.init(config)` | Initializes kintool and detects the desktop or mobile environment. Optional configuration is passed to the REST API client. |
| `kintool.events.on(events, handler)` | Registers handler(s) for event(s); prefixes `mobile.` in the mobile app. |
| `kintool.events.off(events, handler)` | Unregisters handler(s) for event(s); prefixes `mobile.` in the mobile app. |
| `kintool.app` | Returns `kintone.app` or `kintone.mobile.app`. |
| `kintool.space` | Returns `kintone.space` or `kintone.mobile.space`. |
| `kintool.portal` | Returns `kintone.portal` or `kintone.mobile.portal`. |
| `kintool.api` | Returns the `KintoneRestAPIClient` instance. |
| `kintool.ui` | Returns the Kintone UI Component module. |
| `kintool.isMobileApp` | Returns `true` when running in the mobile app. |

- [Kintone JavaScript API Docs](https://kintone.dev/en/docs/kintone/js-api/)
- [Kintone UI Component Docs](https://ui-component.kintone.dev/)
- [Kintone REST API Client References](https://github.com/kintone/js-sdk/tree/main/packages/rest-api-client#references)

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

- Create an Issue - Propose a new feature. Report a bug.
- Share - Share your thoughts on blog, social media, and others.
- Sponsor - Support the maintainers through GitHub Sponsors: [@fathulfahmy](https://github.com/sponsors/fathulfahmy).

For more details, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contributors

Thanks to [all contributors](https://github.com/fathulfahmy/kintool/graphs/contributors)!

## Authors

Fathul Fahmy https://github.com/fathulfahmy

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.
