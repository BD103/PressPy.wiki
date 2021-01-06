This is a complete list of all the current press.json configurations.

## List

|Key|Type|Example|Explanation|Optional|
|---|----|-------|-----------|--------|
|main|string|`"main.py"`|What python script to execute when run|False|
|dependencies|array|`["colorama", "BD103.whl", "flake8"]`|PyPI Packages or `.whl` files to install before run|False|
|include|array|`["data.txt", "config.json", "index.html"]`|Files to include in the program when pressing|False|

## Setup

You should create the press.json file like this:

```json
{
  "main": "start.py",
  "dependencies": [],
  "include": ["sketch.dat"]
}
```

If you need any help, feel free to contact someone in the Discussions section.