To interact with the editor's elements, you must define permissions in your `main` file under `permissions`. All objects and methods will then be available in the `app` object when the scripts run

## Editor

### `editor.dirs.newIconSet`

Allows you to set your own set of icons for directives within Explorer

```js
app.editor.dirs.newIconSet("directories/iconset") // {extension_name}/directories/iconset.json
```

JSON example:
```json
{
    "temp": "directories/svg/temp.svg"
}
```

### `editor.hl.registerProvider`

Registering a provider for custom syntax highlighting. It operates on the principle of return values. Example:

```js
app.editor.hl.registerProvider("structs", (editor) => {
    const regex = /struct\s+([\p{L}_][\p{L}\p{N}_]*)\s*\{/gu;

    const found = [...editor.value.matchAll(regex)].map(m => m[1]);

    return found.map(name => ({
        id: name,
        regex: `\\b${name}\\b`,
        token: "entity.name.type.class"
    }));
});
```

In this example, we register the "structs" highlighting provider (the ID is required). Next, we perform a RegExp search to find structures containing the specific words we want to highlight. Once the words are found, we return an array containing the data we need: id, token, and regex. All fields are required

- `id` - the ID for registering the token
- `token` - the token name. [Explore tokens](https://github.com/cdmtn-dev/codemotion-ide/wiki/%5BEXTENSIONS%5D-Tokens-list)
- `regex` - a standard regex supported by the Ace editor we are using

This example finds all constructs of the type `struct User {` and highlights `User`, creating dynamic highlighting as the constructs appear

### `editor.onChange`

Allows functions to be executed each time the editor changes. These changes include the appearance of a new character or a switch to a different editor

```js
app.editor.onChange((editor) => {
    console.log(`Editor changed! Now cursor at line ${editor.cursor.line} and column ${editor.cursor.column}`)
})
```

### `editor.onClick`

Allows you to execute functions whenever a click occurs within the editor

```js
app.editor.onClick((editor) => {
    console.log(`Editor clicked at line ${editor.cursor.line} and column ${editor.cursor.column}`)
})
```

## Styles

### `css.load`

Allows you to load your own CSS files within the app. There are no content restrictions

```js
app.css.load("index") // {extension_name}/index.css
```

### `theme.new`

Allows you to create a new theme and officially add it to the settings. For now, you can only edit the app's internal CSS variables. To see all available variables, add `theme.new` to the extension's permissions and enter the command `CSSVariables` in the debugger

```js
app.theme.new("Notch", {
    id: "notch",
    variables: {
        "--body-color": "#13151c",
        "--body-color-solid": "#151a25",
        "--body-color-transparent": "#151a255c",
        "--topbar-color": "#13151c",
        "--block-divider-border-color": "#ffffff12",
        "--code-footer-bg": "#0e0f14",
        "--segment-bg": "#191b25",
        "--segment-label": "#ffffff0a",

        "--main-font": "inherit",
        "--code-font": "monospace"
    },
    editorTheme: "nord_dark"
})
```

- `editorTheme` - This field controls the theme of the [Ace editor](https://github.com/ajaxorg/ace/tree/master/src/theme)

## App

### `notification.send`

Allows you to load your own CSS files within the app. There are no content restrictions

```js
app.notification.send(
    {
        type: "danger",
        icon: "done_all",
        title: "My first notification!",
        content: "Hello there"
    }
)
```

**Types:**
- `danger` - for errors and critical issues
- `success` - for successful operations
- `warn` - for warnings

**Icons:**
- The icons use the latest Material Symbols Rounded

**Preview:**


<img width="412" height="102" alt="image" src="https://github.com/user-attachments/assets/5ab00f3c-0415-4f14-adfd-b0fa9ba2fe6f" />
<img width="408" height="108" alt="image" src="https://github.com/user-attachments/assets/7df2cdf3-6665-4b2e-b7b3-befeabf37cd6" />
<img width="412" height="109" alt="image" src="https://github.com/user-attachments/assets/f5addada-d4a3-49cf-adb9-606cee9f160e" />

### `window.create`

Allows you to create your own windows on top of the main application. Example of a window with a link (only https):

```javascript
const win = app.window.create(
    {
        title: "My window",
        url: "google.com" // without protocol
    }
)

win.open()
```

and close:
```javascript
win.close()
```

### `window.close`

Simply closes the current window (the main window)

```javascript
app.window.close()
```

### `http.request`

Allows you to send GET/POST requests that return complete data

```javascript
const h = await app.http.request(
    {
        url: "https://go.yurba.one/api/status"
    }
)
```

`h` returns object:
- `status` - HTTP Status (For example, 200)
- `ok` - `true` if the request was successful and returned data, and `false` otherwise
- `headers` - Response headers
- `data` - Text or JSON from the requested URL

### `audio.play`

Allows for limited audio playback

```js
// plays audio from {extension_name}/sound.mp3
app.audio.play("sound.mp3", {
    speed: 999,
    volume: 2
})
```

Restrictions:
- `volume` - must be at least 0.2 and no more than 0.8. Default value: 0.2
- `speed` - must be at least 0.5 and no more than 4. Default value: 1
- Audio duration must not exceed 30 seconds

If any of these restrictions are violated, the value is reset to the default

### `localization.register`

Allows you to register a language (localization) without adding a file to the program itself

```js
// looks for the path loc/de.json inside the folder with the extension
app.localization.register("de", "loc/de")
```

Arguments:
- The first argument is the language ID, which, according to the standard, must be in abbreviated form. Example: English = en
- The second argument is the path to the localization file

## JS
Extensions run in a VM, so your access to standard JavaScript functions is limited. However, you can enable them here

### `js.clearInterval`
### `js.clearTimeout`
### `js.setInterval`
### `js.setTimeout`

## UI

This permission allows you to interact dynamically with the app's UI. You can add your own custom elements and interact with them.
When an element is created, it is placed in a special container; each extension has its own container, which is isolated from the general UI. At the same time, the creation process returns methods for interaction. Each object has a limited but predefined list of arguments (some may have none, while others may have more).

Let's take a practical look at this. Here's how to create an image, for example:
```javascript
const el = app.ui.createElement("image")
```

Default methods:
- on - Allows you to track events for an object
```javascript
el.on("mouseenter", () => {
    console.log("Hovered!")
})
```
- setSize - Allows you to set the size
```javascript
el.setSize({
    width: 100, // 100px
    height: 100
})
```
- setPosition - Allows you to set the position
```javascript
el.setPosition({
    bottom: 15,
    right: 15
})
```

### Some objects have unique additional methods:

#### image
- src - Allows you to upload a local GIF, PNG, or JPEG image
```javascript
el.src("media/somegif.gif")
```