# `files`

[← Modules](Modules) · [API Reference](API-Reference)

Portable file and directory operations plus archive scanning/extraction. Paths
are resolved from the script's working directory, like every other file API in
OpenLua.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `files` |
| **Source** | `engine/fs/files.c`, `engine/fs/olfs.c`, `engine/fs/archive.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`ini`](Module-ini), [`json`](Module-json), [`data`](Module-data) |

## Quick start

```lua
if files.exists("save.dat") then
    print(files.size("save.dat"))
end

files.mkdir("saves")
files.copy("default.ini", "saves/current.ini")
files.move("saves/current.ini", "saves/active.ini")

for _, e in ipairs(files.list("saves")) do
    print(e.name, e.size, e.directory, e.mode)
end

files.delete("saves/active.ini")
```

## Path queries

### `files.exists(path)`

**Returns:** `true` when the file or directory exists.

### `files.cdir()`

**Returns:** the current working directory as a string.

### `files.cdir(path)`

Changes the working directory. Raises when the path cannot be entered.

**Returns:** nothing.

### `files.nofile(path)`

**Returns:** the directory part of `path`, or `""` when there is none.

### `files.nopath(path)`

**Returns:** the file-name part of `path`, or `nil` when it cannot be
determined.

### `files.size(path)`

**Returns:** the file size in bytes, or `-1` when the path cannot be read.

### `files.ext(path)`

**Returns:** the extension without the dot, or `""` when there is none.

```lua
files.ext("assets/hero.png")    --> "png"
```

## Copy, move and delete

### `files.rename(old, new)`

Renames/moves a path using the filesystem's move operation. Works across
volumes through the same copy+delete path as `files.move`.

**Returns:** `1` on success; raises on failure.

### `files.copy(src, dst)`

Copies a file. Works across volumes.

**Returns:** `1` on success; raises on failure.

### `files.move(src, dst)`

Moves a file. Cross-volume moves use copy + delete.

**Returns:** `1` on success; raises on failure.

### `files.delete(path)`

Deletes a file or a directory tree.

**Returns:** `true` on success, `false` otherwise. It does not raise for a
missing path.

### `files.mkdir(path)`

Creates a directory and any missing parents, best effort. Existing directories
are accepted.

**Returns:** nothing. Inspect `files.exists` afterwards if success matters.

## Listing

### `files.list(path)`

Lists all entries in a directory.

**Returns:** a table of entry tables, or `nil` when the directory cannot be
read. The list is capped at 128 entries and silently truncated beyond that.

### `files.listfiles(path)`

Like `files.list`, but files only.

### `files.listdirs(path)`

Like `files.list`, but directories only.

### Entry fields

Each entry is a table:

| Field | Type | Meaning |
|---|---|---|
| `name` | string | Base name |
| `path` | string | Full path as returned by the filesystem |
| `size` | number | Size in bytes |
| `ext` | string | Extension without the dot |
| `directory` | boolean | `true` for a directory |
| `mode` | string | Three-character `RWE` string (`R`, `W`, `E` or `-`) |

```lua
for _, e in ipairs(files.list("assets")) do
    if not e.directory and e.ext == "png" then
        print(e.name, e.size)
    end
end
```

## Archives

### `files.scan(src)`

Lists archive members.

**Returns:** an array of `{ name, size, directory }` tables, or `nil` plus a
reason string when the archive cannot be read or its format is unsupported.

```lua
local entries, why = files.scan("assets/pack.zip")
if not entries then
    print("scan failed: " .. why)
end
```

`name` uses forward slashes and `size` is the uncompressed byte count. A
single-file `.bz2` stream stores no size, so scanning decompresses it once to
count bytes and verify CRCs; `.tar.bz2` is decompressed the same way.

### `files.extract(src, dst)`

Extracts every archive member below `dst`, creating missing directories.

**Returns:** `1` on success, or `0` plus a reason string on failure.

### `files.extractfile(src, name, dst)`

Extracts one member.

- If `dst` is an existing directory or ends in `/`, the member's base name is
  appended.
- Otherwise `dst` is the destination file path.

**Returns:** `1` on success, or `0` plus a reason string on failure.

### Synchronous aliases

`files.threadextract` and `files.threadextractfile` are registered as aliases
for `extract`/`extractfile`. They run synchronously and block the caller.

## Supported archive formats

| Format | Notes |
|---|---|
| ZIP | Stored and deflate entries, ZIP64, directories. Encrypted entries and other compression methods are rejected. |
| TAR | ustar, GNU long names and pax `path`/`size` headers. |
| TAR.GZ / TGZ | gzip-compressed tar, detected from the decompressed stream. |
| TAR.BZ2 / TBZ2 / TBZ | bzip2-compressed tar, detected from the decompressed stream. |
| GZIP | Single compressed file; member name is the file name with `.gz`/`.tgz` removed. |
| BZIP2 | Single compressed file; member name is the file name with `.bz2`/`.tbz2`/`.tbz` removed. |

RAR, 7z and xz are recognised but return `unsupported archive format`: no
decoder for those containers is vendored.

## Safety

Member names containing `..`, absolute paths or device prefixes are rejected
before any file is written. Extraction writes each target through a `.part`
file and renames on success, so a failed extraction does not leave a truncated
destination. Parent directories must be creatable; missing directories are
created by the extractor.

## Notes and limits

- Directory listings are capped at 128 entries per call. There is no offset or
  continuation argument; list a narrower subdirectory when you need more.
- `files.mkdir` is best effort and returns nothing. Check the result with
  `files.exists`.
- `files.delete` removes a directory tree recursively; be careful with paths
  that resolve above your app directory.
- `files.rename` uses the same copy+delete fallback as `files.move`, so it may
  be slower across volumes.
- Archive extraction is synchronous. The `thread*` names are source-compatible
  aliases, not background jobs.
- There is no file read/write byte API here. Use `json`, `ini`, `data` or the
  standard Lua I/O functions for file contents.
- The 128-entry list cap and the archive limits are implementation choices, not
  OneLua API guarantees.

## Related

- [`ini`](Module-ini) — sectioned configuration files.
- [`json`](Module-json) — structured data files.
- [`data`](Module-data) — save slots under `PSP/SAVEDATA`.
- [API Reference](API-Reference) — conventions and module index.
