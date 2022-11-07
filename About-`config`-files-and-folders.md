### Preface
- _This page may be of interest to people who need to make adjustments to *how* mods do their thing, such as server hosts and modpack developers._ 
- _It probably won't be of interest to the average player._
---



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

## Formats of config files
- Config files are often written in JSON or TOML formats, which can opened and modified in a standard text editor.
- File extensions usually match these formats (`.json`, `.toml`), but other extensions can be found also, e.g., `.cfg`, `.ini`, and `.properties`.

## Exceptions to naming convention
Some mods use config files that don't follow this standard naming pattern.
- They might not use a non-default file suffix, or they might not use any suffix.
- They might nest a collection of config files into an additional folder.