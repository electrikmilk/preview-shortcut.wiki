### HTML

Place an HTML tag with the ID `shortcut-preview` where you'd like the preview to render. You can provide another selector if you'd like in the next step.

```html
<div id="shortcut-preview"></div>
```

### Load a Shortcut

```typescript
const preview = new ShortcutPreview({
    selector? : string // default: "#shortcut-preview"
    name? : string
    url? : string
    data? : object // plist as JSON data
    header? : boolean // default: true
    meta? : boolean // default: true
    framework7 : Framework7 // Provide your own Framework7 instance if you also use it, defaults to internal instance
});
```