---
name: gjs
description: Run GJS JavaScript modules from the command line and query file metadata asynchronously with Gio and GLib.
metadata:
  languages: "javascript"
  versions: "1.82.3"
  revision: 1
  source: community
  tags: "gnome,gjs,gio,glib,javascript,esm"
  updated-on: "2026-12-26"
---

# GJS command-line modules

GJS runs JavaScript with access to GNOME libraries through GObject Introspection.
Use `gjs -m` to run a file that uses ES module imports and top-level `await`.
For code that needs the Shell panel or window manager, see
`chub get gnome/shell-extensions --lang js`.

## Read file metadata without loading the file

Save this as `inspect.js`. It needs GJS, Gio and GLib, and runs without a desktop session.

```js
import Gio from 'gi://Gio';
import GLib from 'gi://GLib';

Gio._promisify(Gio.File.prototype, 'query_info_async', 'query_info_finish');

if (ARGV.length !== 1)
    throw new Error('Usage: gjs -m inspect.js PATH');

const file = Gio.File.new_for_path(ARGV[0]);
const info = await file.query_info_async(
    'standard::display-name,standard::size',
    Gio.FileQueryInfoFlags.NONE,
    GLib.PRIORITY_DEFAULT,
    null
);
print(`${info.get_display_name()}: ${info.get_size()} bytes`);
```

In a scratch directory containing the module, run:

```sh
gjs --version
printf 'hello' > 'small file.txt'
gjs -m inspect.js 'small file.txt'
# small file.txt: 5 bytes
```

- `ARGV` starts with the first argument after the script name. Quote paths with spaces.
- `Gio.File.new_for_path()` creates a file handle. A missing path fails when
  the query runs. Let that error propagate for a nonzero CLI exit, or catch it
  around `await` if the caller can recover.
- Request each attribute you read from the returned `Gio.FileInfo`. The size
  is in bytes, so a UTF-8 string can occupy more bytes than characters.
- `Gio._promisify()` pairs the callback API with its finish method. Omit the
  callback to get a promise. The final `null` means no `Gio.Cancellable`.

## Resolve imports

Use `gi://` for introspected libraries and relative paths with file extensions
for local modules. If a library has multiple API versions, select one explicitly,
for example `import Gtk from 'gi://Gtk?version=4.0';`. A missing typelib requires
the corresponding system package. Installing an npm package won't supply it.

## References

- [GNOME JavaScript introduction](https://gjs.guide/guides/gjs/intro.html)
- [File operations in GJS](https://gjs.guide/guides/gio/file-operations.html)
- [Gio.File.query_info_async parameters](https://docs.gtk.org/gio/method.File.query_info_async.html)
- [GJS API reference](https://gjs-docs.gnome.org/)
