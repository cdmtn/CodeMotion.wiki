# Welcome!
Welcome to the mini-wiki on creating your own extension in CodeMotion for beginners!
On this page, you’ll find a brief introduction to creating your own extensions for the CodeMotion IDE.

> [!NOTE]
>You won’t be able to publish them officially just yet, as we don’t currently have a distribution service for this. Similarly, the extensions are still in the early stages, just like the IDE itself. Please report any [issues](https://github.com/cdmtn-dev/codemotion-ide/issues) you encounter with them in the Issues section.

> [!IMPORTANT]
> Before working with extensions, go to Tools -> Appearance. Locate “Developer mode” and enable it. Once you've done that, the Debugger Window will become available, displaying all extension logs.
<img width="500px" height="100%" alt="Frame 1 (2)" src="https://github.com/user-attachments/assets/137c3654-1da4-449b-b183-0ddeccd1b336" />

<br><br>
Let's start by looking at how to properly create and track your extension. First, navigate to the project folder (root) and create an "extensions" folder there:

<img width="400px" height="100%" alt="Frame 1 (1)" src="https://github.com/user-attachments/assets/987170c4-b408-4614-8ea9-484d8a484688" />

Next, you don’t need to enter your extension’s name anywhere—you just need to create a folder with the name of your extension (e.g., my-cool-extension). After that, create a `package.json` file inside it—this will serve as your extension’s IDE configuration

> Minimum contents of `package.json`

```json
{
    "name": "my-cool-extension",
    "displayName": "My cool extension",
    "description": "This is my personal cool extension for CodeMotion IDE!",
    "version": "1.0",
    "main": "index",
    "dependencies": {},
    "icon": "icon.png",
    "permissions": [
        "editor.onChange",
        "editor.onClick",
        "editor.language.register",
        "editor.hl.getRules",
        "editor.docs.register",
        "tools.regex.gen"
    ]
}
```

Breakdown of each line:
- `name`: ID of your extension
- `displayName`: This name will appear in the list of extensions
- `description`: This description will appear in the list of extensions
- `version`: Extension version
- `main`: Refers to the full path to the .js file inside the extension folder
- `dependencies`: This line helps you understand which extension_modules you should include. The modules immediately execute the internal JavaScript file and load the `permissions`. Here's an example of how to include the @google-design demo module:
```json
"dependencies": {
  "@google-design": "1.0.0"
},
```
- `icon`: accepts only PNG/SVG files
- `permissions`: Permissions that the extension can use to extend its functionality. Each feature requires specific permissions, and the debugger window indicates which permissions the extension uses.

THAT'S IT! You've created your own extension from scratch. Now, if you've done everything correctly and included this minimal example in your `execFile`, you'll see the result in the debugger window:
```javascript
console.log(`Hello from ${APP.name}!`)
```
<img width="756" height="154" alt="image" src="https://github.com/user-attachments/assets/4ea5f3c0-bc0f-4709-be18-f6ab17f6b66c" />
