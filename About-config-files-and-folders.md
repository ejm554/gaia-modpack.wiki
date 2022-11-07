_**Preface:** This page may only be of interest to people who need to make adjustments to *how* mods do their thing, such as server hosts and modpack developers. It probably won't be of interest to the average player._


## Types of config files
Normally, there are three types of config files that are associated with a mod: _client, common_ and _server._ The following table provides basic information about each. 

| Type   | Loaded           | Synced to Client | Client Location                            | Server Location                    | Default File Suffix |
|--------|------------------|------------------|--------------------------------------------|------------------------------------|---------------------|
| CLIENT | Client Side Only | No               | .minecraft/config                          | N/A                                | -client             |
| COMMON | On Both Sides    | No               | .minecraft/config                          | <server_folder>/config             | -common             |
| SERVER | Server Side Only | Yes              | .minecraft/saves/<level_name>/serverconfig | <server_folder>/world/serverconfig | -server             |

_Table credit: [MinecraftForge Documentation](https://docs.minecraftforge.net/en/1.19.x/misc/config/#registering-a-configuration)_

### Example
The following files are used by the Create mod, but note that some mods will only have one or two files. Create happens to use all three.

* `create-client.toml`
* `create-common.toml`
* `create-server.toml`

### Details about each type [^DetailsAboutEachType]
**COMMON:**
* Common mod config for configuration that needs to be loaded on both environments.
* Loaded on both servers and clients.
* Stored in the global config directory.
* Not synced.
* Suffix is "-common" by default.

**CLIENT:**
* Client config is for configuration affecting the ONLY client state such as graphical options.
* Only loaded on the client side.
* Stored in the global config directory.
* Not synced.
* Suffix is "-client" by default.

**SERVER:**
* Server type config is configuration that is associated with a server instance.
* Only loaded during server startup.
* Stored in a server/save specific "serverconfig" directory.
* Synced to clients during connection.
* Suffix is "-server" by default.

Note: In some older versions, there may also be an additional type, "PLAYER", which is for configuration that is associated with a player, e.g., preferences around machine states.

## Formats of config files
- Config files are often written in JSON or TOML formats, which can opened and modified in a standard text editor.
- File extensions usually match these formats (`.json`, `.toml`), but other extensions can be found also, e.g., `.cfg`, `.ini`, and `.properties`.

## Exceptions to naming convention
Some mods use config files that don't follow this standard naming pattern.
- They might not use a non-default file suffix, or they might not use any suffix.
- They might nest a collection of config files into an additional folder.

[^DetailsAboutEachType]: Source: [MinecraftForge JavaDocs](https://github.com/MinecraftForge/MinecraftForge/blob/c3e0b071a268b02537f9d79ef8e7cd9b100db416/fmlcore/src/main/java/net/minecraftforge/fml/config/ModConfig.java#L108-L136)
