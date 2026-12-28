# EON Client website

The website for EON Client, a Minecraft client in beta. Plain HTML, no build step.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.

## Mod files

- `mods/versions.json` is the signed list that every installed copy of the mod reads to update itself. Never move, rename or reformat it.
- To release a version, publish the new jars first. Replace `mods/versions.json` only once they are live.
- `mods/fabric-api/` holds unmodified Fabric API releases from Modrinth (Apache-2.0).

## Launcher

- `launcher/` holds the setup file of the EON Client Beta Launcher and `latest.yml`, which every installed launcher reads to update itself.
- To release a version, publish the new setup file first and replace `latest.yml` only once it is live. GitHub takes no file over 100 MiB.
- The page shows the version, size and SHA-256 of the setup file. Change them together with it.

## With every release

- Go through the whole page, not only one section: description, first text, module list, "What's in EON Client", feature sections, pictures, updates, install steps and terms.
- Only the newest version may be called "new". "Updates" keeps the last three versions.
- Delete pictures nothing uses, and mod files older than the version before the newest one.
