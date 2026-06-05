To interact with the editor's elements, you must define permissions in your `main` file under `permissions`. All objects and methods will then be available in the `app` object when the scripts run

## Editor

### `editor.dirs.newIconSet`

Allows you to set your own set of icons for directives within Explorer

```js
editor.dirs.newIconSet("directiories/iconset") // {extension_name}/directiories/iconset.json
```

### `editor.docs.register`

Allows you to register documentation: when you hover over a word, a tooltip will appear with a hint for the function/method/object

```js
editor.docs.register("docs/documentation") // {extension_name}/docs/documentation.json
```

JSON example:
```json
{
    "__$props__": {
        "onMode": "prettyscript"
    },
    "for": {
        "type": "operator",
        "description": "The for statement creates a loop that consists of three optional expressions",
        "example": "for (initialization; condition; afterthought) \n\tstatement",

        "sources": [
            {
                "url": "https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for",
                "title": "MDN"
            }
        ]
    }
}
```

*`sources` and `example` is optional*

<img width="444" height="275" alt="image" src="https://github.com/user-attachments/assets/fe395b43-2fa8-438e-b066-0a1c81a9b426" />