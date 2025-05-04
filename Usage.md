### Basic Preview

Place an HTML tag with the ID `shortcut-preview` where you'd like the preview to render and instantiate the class with some JSON data or plist string or binary as an `ArrayBuffer`.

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
    selector? : string // default: "#shortcut-preview"
    name? : string // Title of the Shortcut
    url? : string // URL to plist or JSON Shortcut data
    data? : object // plist as JSON data
    header? : boolean // Whether to show header with icon and title, default: true.
    meta? : boolean // Whether to show Shortcut meta data like accepted input types, etc. default: true
    framework7 : Framework7 // Optional: provide your own Framework7 instance if needed
});
```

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