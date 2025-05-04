### Basic Preview

Place an HTML tag with the ID `shortcut-preview` where you'd like the preview to render and instantiate the class with some JSON data or plist string or binary as an `ArrayBuffer`. You can also provide a URL to a JSON or plist file.

```html
<div id="shortcut-preview"></div>
```

```javascript
const preview = new ShortcutPreview({
    data: {},
    // or…
    url: "",
});
```

### Create Shortcut Preview

```typescript
const preview = new ShortcutPreview({
    selector? : string
    name? : string
    url? : string
    data? : object
    header? : boolean
    meta? : boolean
    framework7 : Framework7
});
```

| Option       | Type                  | Default               | Description                                                                        |
|--------------|-----------------------|-----------------------|------------------------------------------------------------------------------------|
| `data`       | `object \| string`    |                       | Accepts object, property list (plist) string, or plist binary as an `ArrayBuffer`. |
| `url`        | `string`              |                       | Accepts URL to JSON or plist file.                                                 |
| `header`     | `boolean`             | `true`                | Show header containing icon and name.                                              |
| `meta`       | `boolean`             | `meta`                | Show inputs and outputs, details and setup.                                        |
| `selector`   | `string`              | `”#shortcut-preview”` | Set custom HTML selector to render the preview to.                                 |
| `name`       | `string`              | `”Shortcut”`          | Set display name of Shortcut. Only applies if `header` is `true`.                  |
| `framework7` | `Framework7` instance |                       | Provide your Framework7 instance if your application uses it.                           |

You may toggle these properties if you run one of the load methods below afterwards.

### Load Shortcut

```javascript
const preview = new ShortcutPreview(…);

preview.load(data);
```

### Load by URL

```javascript
const preview = new ShortcutPreview(…);

preview.loadURL(url: string)
```