You can get a list of all images and their tags hosted on any instance of zot. All you need is a server URL (and credentials if required)

## Command: zot images

List all images or get a specific image by its name.

### Synopsis

List images hosted on zot

```
zot images [flags]
```

### Options

```
  -h, --help            help for images
  -n, --name string     List image details by name
  -o, --output string   Specify output format [text/json/yaml]
      --url string      Specify zot server URL if not configured
  -u, --user string     User Credentials of zot server in "username:password" format
```

### Examples

```console
➜ zot images -n c3/python3 | head -5
* c3/python3
  * commit-708e387
  * commit-708e387-squashfs
  * commit-4cda580
  * commit-4cda580-squashfs
```

- It also supports formatting of the output. Currently it supports 3 output formats
1. Text - As shown above [default]

2. JSON
```console
➜ zot images -n c3/python3 -o json | head -5
{
"name": "c3/python3",
"tags": [
    "commit-708e387",
    "commit-708e387-squashfs",
```
3. YAML
```console
➜ zot images -n c3/python3 -o yaml | head -5
name: c3/python3
tags:
- commit-708e387
- commit-708e387-squashfs
- commit-4cda580
```