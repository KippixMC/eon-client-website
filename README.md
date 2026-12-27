# EON Client website

The website for EON Client, a Minecraft client in beta. Plain HTML, no build step.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.

## Mod files

- `mods/versions.json` is the signed list that every installed copy of the mod reads to update itself. Never move, rename or reformat it.
- To release a version, publish the new jars first. Replace `mods/versions.json` only once they are live.
- `mods/fabric-api/` holds unmodified Fabric API releases from Modrinth (Apache-2.0).
