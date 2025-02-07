### HTML

Place an HTML tag with the ID `shortcut-preview` where you'd like the preview to render. You can provide another selector if you'd like in the next step.

```html
<div id="shortcut-preview"></div>
```

### Load a Shortcut

```typescript
const preview = new ShortcutPreview({
    selector? : string // default: "#shortcut-preview"
    name? : string // Title of the Shortcut
    url? : string // URL to plist or JSON Shortcut data
    data? : object // plist as JSON data
    header? : boolean // default: true
    meta? : boolean // default: true
    framework7 : Framework7 // Optional: provide your own Framework7 instance if needed
});
```