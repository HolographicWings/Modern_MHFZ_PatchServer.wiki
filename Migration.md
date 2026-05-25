# Migration from previous Patch Servers

Modern MHFZ Patch Server is intended as a successor to the previous patch servers and migration is possible.

The previous features are all preserved, to ensure a compatibility with previous launchers based on LilButter's patch method.

## Main differences

Folders:
- `game/` folder is now `Game/Base/<version>/`.
- `images/` folder is now `Files/`.

Config:
- `PatchPort` setting is now `WebServer > Port`.
- `ImagePort` doesn't exist anymore since everything is under the same Web Server.
- `GameFolder` setting is now generated from `RootFolder` (`<RootFolder>/Game`).
- `ImageFolder` setting is now generated from `RootFolder` (`<RootFolder>/Files`).
- `Force` setting is now `GameData > ForceUpdate`.
- `MaxClients` setting is now `WebServer > MaxClients`.

## Before migrating

Back up your current patch server folder.

At minimum, preserve:

- game patch files;
- launcher public files;
- old configuration;
- any custom scripts or hosting rules.

## Step 1: Prepare the new folder

Create a clean folder for Modern MHFZ Patch Server:

```text
Modern_MHFZ_PatchServer/
+- Modern_MHFZ_PatchServer.exe
+- config.json
+- Game/Base/
```

Start once if you want the server to generate a default `config.json` and the working directories, then stop it and edit the file.

## Step 2: Configure the patch server

Adapt the previous settings to the new `config.json`

- `PatchPort` setting is now `WebServer > Port`.
- `ImagePort` doesn't exist anymore since everything is under the same Web Server.
- `GameFolder` setting is now generated from `RootFolder` (`<RootFolder>/Game`).
- `ImageFolder` setting is now generated from `RootFolder` (`<RootFolder>/Files`).
- `Force` setting is now `GameData > ForceUpdate`.
- `MaxClients` setting is now `WebServer > MaxClients`.

## Step 3: Move the base game files

Set `BasePackageVersion` from the `config.json` to the value of your choice

Example:

```json
"BasePackageVersion": "v1.0"
```

Move the main game files from:

```text
game/
```

to

```text
Game/Base/<BasePackageVersion>/
```

Example:

```text
Modern_MHFZ_PatchServer/
+- Game/
   +- Base/
      +- v1.0/
         +- ... game files ...
```

If you use another version name, change both the folder and the config value.

## Step 4: Move launcher files

Move the launcher files from:

```text
images/
```

to

```text
Files/
```

Example:

```text
Files/launcher/banner.png
Files/news.json
```

They become available at:

```text
/files/launcher/banner.png
/files/news.json
```

## Change the Admin Panel password

Edit `WebServer > AdminPanel > Password` in the `config.json`

## After migration

Once the new server is confirmed working:

- keep the old server backup for a while;
- document your package names and versions;
- keep admin credentials private;
- avoid editing generated files manually.
