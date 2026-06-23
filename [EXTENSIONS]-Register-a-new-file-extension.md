## Welcome!

This is a brief guide on how to associate a file extension with a specific program

## package.json

In your extension's package.json file, you need to add the following line:
```json
"fileExtensions.register": "language/fileExtensions"
```

Where the value is the absolute path to the file containing your configuration. Example JSON configuration (example of the fileExtensions.json file):
```json
{
    "slimconfig": {
        "icon": "language/config-icon.svg",
        "name": "Slim Config File",
        "mode": "json"
    }
}
```

Where:
- `icon` - The absolute path to the icon. Accepts only .svg or .png formats
- `name` - The name that will be displayed when the file is opened in the editor
- `mode` - The language in which the file will open (you can specify custom languages if they are registered)
