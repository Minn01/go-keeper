# Go Keeper

Go Keeper organizes files in your `Downloads` and `Desktop` folders and deletes
old files according to retention settings you control.

> [!WARNING]
> Cleanup permanently deletes expired files; it does not move them to the Trash.
> Review your settings with `./gokeeper config show` before running cleanup.
> There is no dry-run mode or confirmation prompt.

## Build and run

Install Go 1.26.3 or later, then run these commands from the project directory:

```sh
# Build the executable.
go build -o gokeeper .

# Review the settings before cleaning any files.
./gokeeper config show
```

The examples below use this local executable. If you put it in a directory on
your `PATH`, you can use `gokeeper` instead of `./gokeeper`.

You can also run any command directly from the source without building first:

```sh
go run . config show
go run . config path
go run . downloads
go run . desktop
```

## Command reference

| Command | What it does |
| --- | --- |
| `./gokeeper` | Prints the available commands. |
| `./gokeeper config show` | Displays the current retention settings. Does not clean files. |
| `./gokeeper config path` | Prints `Config: ` followed by the configuration file path. Does not clean files. |
| `./gokeeper downloads` | Sorts Downloads files into categories and deletes expired files. |
| `./gokeeper desktop` | Moves Desktop images into Screenshots, moves other files to Downloads, and deletes expired screenshots. |

Commands always use the current user's home directory (`~/Downloads` and
`~/Desktop`), regardless of where you run the executable. Custom folder paths
are not supported.

### Organize and clean Downloads

```sh
./gokeeper downloads
```

This command creates five category folders inside `~/Downloads`:

| Folder | Files placed here | Default retention |
| --- | --- | --- |
| `Code Related` | Recognized code and configuration extensions, such as `.go`, `.js`, `.py`, `.json`, and `.yaml` | 90 days |
| `Documents Related` | Files recognized as text or PDF, after checking code extensions | 30 days |
| `Installers` | `.dmg`, `.pkg`, `.app`, `.iso`, `.zip`, `.rar`, `.7z`, `.tar`, and `.gz` files | 30 days |
| `Media Related` | Files recognized as images, video, or audio | 60 days |
| `Others` | Files that do not match the categories above | 30 days |

For each file directly in Downloads, Go Keeper deletes it if it is expired;
otherwise, it moves it into its category folder. If the destination already
exists, the move is skipped. It then deletes expired entries already inside
the category folders.

File age is measured from the **last modified time**, not the download date or
the date the file was moved. A file expires when its age is greater than the
configured number of days (each day is 24 hours).

Directories directly in Downloads are not sorted. Cleanup does not recurse
into subfolders, but expired empty directories inside category folders can be
removed. A category set to `null` is skipped for both sorting and deletion.

### Organize and clean Desktop

```sh
./gokeeper desktop
```

This command:

1. Creates `~/Desktop/Screenshots` if needed.
2. Moves Desktop files recognized as images into that folder, regardless of their names.
3. Moves other Desktop files into `~/Downloads`.
4. Deletes expired entries in `~/Desktop/Screenshots` only if their names start with `Screenshot` (case-sensitive).

Screenshot expiration also uses the last modified time. Images with other
names remain in the Screenshots folder even when they are old. Existing
Desktop directories are not moved, and screenshot cleanup does not recurse
into subfolders; eligible empty directories can be removed.

Make sure `~/Downloads` exists before running this command. Non-image files
are skipped if Downloads already contains a file with the same name. Image
moves do not have that duplicate-name check and can replace an existing image
in Screenshots on systems that allow it.

Desktop cleanup does not sort or clean Downloads. To also process files moved
there, run the commands in this order after reviewing your settings:

```sh
./gokeeper desktop
./gokeeper downloads
```

## Configuration

Go Keeper creates a JSON configuration file with the defaults on its first
run, including when you run a configuration command or print usage.

### View your settings and find the file

```sh
# Show the active retention periods in days.
./gokeeper config show

# Show where the JSON configuration is stored.
./gokeeper config path
```

The configuration lives in your operating system's user configuration directory,
inside `go-keeper/config.json`. Use `config path` to get the exact location on
your machine.

### Change retention periods

Open the file reported by `config path` in a text editor. The default content is:

```json
{
  "downloads": {
    "Code Related": 90,
    "Documents Related": 30,
    "Installers": 30,
    "Media Related": 60,
    "Others": 30
  },
  "screenshotsExpirationDays": 30
}
```

Change the numbers to the number of days you want to keep files, save the file,
and run `./gokeeper config show` to check the result. Changes take effect on the
next command; there is no configuration-editing command.

For example, to keep documents for 60 days and leave installers untouched,
change these two entries in the full configuration:

```json
"Documents Related": 60,
"Installers": null
```

Keep these rules in mind:

- Use the category names exactly as shown, including capitalization and spaces.
- A download category set to `null` or omitted from `downloads` is neither sorted nor cleaned. `config show` displays an explicit `null` as `<nil>`.
- Use positive whole numbers for retention periods. Zero and negative values do **not** disable deletion; they make files eligible immediately once their modified time is in the past.
- `screenshotsExpirationDays` has no disable option. Keep it as a positive whole number; omitting it or setting it to `null` results in zero days.
- Existing configuration files are not merged with the defaults. Keep every setting you want to use in the file.
- The file must be valid JSON, with no comments or trailing commas. Invalid JSON stops the command with an error.
