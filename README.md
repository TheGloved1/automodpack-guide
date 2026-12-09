# AutoModpack setup guide for Fabric servers

AutoModpack lets players download the mods and files used by your server when
they first join. It also keeps their copy updated when you change the pack.

This guide assumes that you already have a working **Fabric server** and know
how to start and stop it.

## Before you start

You need:

- A Java Edition Minecraft Fabric server.
- The same Minecraft version and Fabric Loader version on the server and on
  the clients.
- A backup of the server and each player's Minecraft instance.
- AutoModpack downloaded from a trusted source:
  [Modrinth](https://modrinth.com/project/automodpack),
  [CurseForge](https://www.curseforge.com/minecraft/mc-mods/automodpack), or
  the [official GitHub releases](https://github.com/Skidamek/AutoModpack/releases).

Only use AutoModpack with servers you trust. The server can send executable
files, including mod `.jar` files, to a player's computer.

## 1. Install AutoModpack on the server

1. Stop the server.
2. Open the server's `mods` folder.
3. Put the downloaded AutoModpack `.jar` file in that folder.
4. Start the server.

On its first start, AutoModpack creates its files and publishes an initial
modpack. It normally includes the server's `mods` folder automatically.

If the server stops with a loader or dependency error, check that you
downloaded the Fabric version for the same Minecraft version as the server.

## 2. Install AutoModpack on the client

Every player must also install the same AutoModpack `.jar` in the `mods` folder
of the Minecraft instance they use to join the server.

Players do not need to manually install every server mod. AutoModpack downloads
the pack after they connect.

## 3. Add or change mods

For normal server mods:

1. Stop the server.
2. Add, remove, or replace the mod in the server's `mods` folder.
3. Start the server again.

AutoModpack usually detects the change when the server starts. To publish the
pack manually after changing files, run this command from the server console or
as an operator:

```text
/automodpack generate
```

Players receive the updated pack the next time they connect or launch the
game. They may need to restart Minecraft if a regular mod was added, removed,
or updated.

## Client-only mods and extra files

AutoModpack has two ways to put files in the client pack:

1. `from-server` rules copy matching files from the server's normal folders.
2. Files in `automodpack/host-modpack/<group>/` are included directly, even if
   the server itself does not use them.

For the default `main` group, put client-only mods and other client files here:

```text
automodpack/host-modpack/main/mods/example-client-mod.jar
automodpack/host-modpack/main/resourcepacks/example-pack.zip
automodpack/host-modpack/main/shaderpacks/example-shader.zip
```

This is useful for client-only mods such as visual, interface, shader, or
performance mods. The server does not load files from this folder; it only
publishes them to clients.

To keep a server file out of the client pack, add its path to `exclude` in the
server configuration. For example:

```toml
[groups.main]
exclude = ["mods/server-only-mod.jar", "kubejs/server_scripts/**"]
```

The default server-side-mod detection also tries to remove dedicated-server
mods automatically, but use an explicit `exclude` rule when a file must never
reach clients.

After adding or removing files, publish the new generation:

```text
/automodpack generate
```

Do not put server secrets, world backups, passwords, or other private files in
the published folders. Anything included in the pack can be downloaded by
players.

## Server configuration

AutoModpack creates a server configuration inside the `automodpack` folder on
first start. Depending on the AutoModpack release, the file is named
`server.toml` or `server.conf`; edit the file that your installation created
and keep its existing syntax.

After changing settings, run:

```text
/automodpack config reload
```

Restart the server instead if you prefer. If you change a `[network]` setting,
also run:

```text
/automodpack host restart
```

The tables below list the server options. A dotted name means the option is in
that section, such as `network.connection-mode` inside `[network]`.

### General options

| Option | Default | What it does |
| --- | --- | --- |
| `modpack-host` | `true` | Runs AutoModpack's built-in download host. Set to `false` when using an external host or proxy. |
| `generate-modpack-on-start` | `true` | Publishes a new pack generation at startup when files changed. |
| `require-modpack` | `true` | Requires players to use AutoModpack. Set to `false` to make the pack optional. |
| `accepted-loaders` | Current loader | Allows additional modloaders to join. The server's own loader is always accepted. |
| `advertise-versions-to-sync` | `true` | Advertises the Minecraft and loader versions that supported launchers can switch to. |
| `self-updater` | `false` | Lets AutoModpack update itself on the server from Modrinth. |

### `[modpack]` options

| Option | Default | What it does |
| --- | --- | --- |
| `modpack.name` | `""` | Name shown to players. |
| `modpack.auto-exclude-server-side-mods` | `"METADATA"` | How dedicated-server jars are removed: `DISABLED`, `METADATA`, or `PLATFORMS`. This is best-effort; use `exclude` for a guaranteed rule. |
| `modpack.exclude` | `["**/.*", "**/.*/**", "**/*.{tmp,disabled,bak}"]` | File patterns excluded from every group unless a `!` exception is added. |
| `modpack.editable` | `["options.txt", "config/**"]` | Files that players may change locally. Their edits survive pack updates until the server changes that file. |

### `[categories.<id>]` options

Categories organize optional groups in the player's selection screen. Replace
`<id>` with a lowercase ID.

| Option | Default | What it does |
| --- | --- | --- |
| `categories.<id>.name` | `""` | Section heading. Blank uses the category ID. |
| `categories.<id>.description` | `""` | Short description under the heading. |
| `categories.<id>.pick` | `"ANY"` | Selection type: `ANY` for checkboxes, `AT_MOST_ONE` for one choice or none, or `EXACTLY_ONE` for one required choice. |

`REQUIRED` and `AUTOMATIC` groups cannot be placed in an exclusive category.

### `[groups.<id>]` options

Every group maps to a folder at `automodpack/host-modpack/<id>/`. The default
group is `main`.

| Option | Default | What it does |
| --- | --- | --- |
| `groups.<id>.name` | `""` | Label shown to players. Blank uses the group ID. |
| `groups.<id>.description` | `""` | Short description shown on the group card. |
| `groups.<id>.category` | `""` | Optional category ID. |
| `groups.<id>.selection` | `"OPTIONAL"` (`"REQUIRED"` for `main`) | Install behavior: `REQUIRED`, `RECOMMENDED`, `OPTIONAL`, or `AUTOMATIC`. |
| `groups.<id>.requires` | `[]` | Groups that are installed whenever this group is selected. |
| `groups.<id>.conflicts` | `[]` | Groups that cannot be installed with this group. Declaring the conflict on one side is enough. |
| `groups.<id>.compatible-platforms` | `[]` | Platforms allowed to use the group, such as `windows`, `linux`, `macos`, or `steamdeck`. Empty allows all platforms. |
| `groups.<id>.auto-exclude-server-side-mods` | Inherits `modpack.auto-exclude-server-side-mods` | Per-group override: `DISABLED`, `METADATA`, or `PLATFORMS`. |
| `groups.<id>.from-server` | `mods/*.jar`, `kubejs/**`, `emotes/*` for `main` | Patterns copied from the server root into this group. |
| `groups.<id>.exclude` | `kubejs/server_scripts/**` for `main` | Additional patterns excluded from this group. A `!` pattern can add an exception within the list. |
| `groups.<id>.editable` | `[]` | Additional editable patterns for this group. |

File patterns use `/` and are relative to the Minecraft game directory. `*`
matches one folder level and `**` matches recursively. `exclude` and `editable`
do not add files by themselves; they only change files selected by a group.

### `[network]` options

| Option | Default | What it does |
| --- | --- | --- |
| `network.connection-mode` | `"HOLEPUNCH"` | `HOLEPUNCH` shares the Minecraft port, `MAGIC` shares the port when possible or uses `bind-port`, and `HTTP` uses `bind-port`. |
| `network.bind-address` | `""` | Local address for a dedicated listener. Blank listens on all interfaces. |
| `network.bind-port` | `-1` | Dedicated listener port when the selected connection mode needs one. |
| `network.advertised-host` | `""` | Public hostname sent to clients. Blank uses the address the player joined. |
| `network.advertised-port` | `-1` | Public port sent to clients. `-1` uses the joined port. |
| `network.bandwidth-limit` | `0` | Per-client upload limit in MiB/s. `0` means unlimited. |
| `network.disable-internal-tls` | `false` | Disables AutoModpack's built-in TLS. Use only when a trusted external TLS proxy terminates encryption. |
| `network.accept-proxy-protocol` | `false` | Accepts HAProxy PROXY protocol headers. Enable only behind a trusted proxy. |

For a basic Fabric server, keep `HOLEPUNCH`; it normally needs no additional
router port beyond the Minecraft server port.

### `[secrets]` options

| Option | Default | What it does |
| --- | --- | --- |
| `secrets.validate` | `true` | Requires a login-issued secret for pack downloads. Standalone hosts default to `false`. |
| `secrets.lifetime-hours` | `336` | How long a download secret remains valid. `336` hours is 14 days. |

### `[export-http]` options

These options are for serving the pack from a static HTTPS host instead of the
built-in host.

| Option | Default | What it does |
| --- | --- | --- |
| `export-http.directory` | `""` | Directory where AutoModpack exports the static `head`, `journal`, and `objects/` pack tree after publishing. |
| `export-http.include-all` | `false` | Includes files that could otherwise be downloaded from Modrinth or CurseForge in the static export. |

### Unmodded-client prompt options

These options matter when `require-modpack = false`.

| Option | Default | What it does |
| --- | --- | --- |
| `nag.enabled` | `true` | Shows a chat prompt to players without AutoModpack. |
| `nag.message` | `Install the AutoModpack mod to get this server's modpack!` | Prompt text. |
| `nag.clickable-message` | `Click here to get the AutoModpack!` | Text of the clickable link. |
| `nag.clickable-link` | AutoModpack on Modrinth | Link opened when clicked. |

## Client configuration options

Players normally do not need to edit these settings. They are stored in the
client instance's `automodpack/client.conf` file. Some releases may use a
different extension; edit the client file created by that release.

| Option | Default | What it does |
| --- | --- | --- |
| `update-selected-modpack-on-launch` | `true` | Downloads and applies the selected pack during launch. When `false`, the client waits until it joins the server. |
| `self-updater` | `false` | Checks Modrinth for AutoModpack updates. This does not disable modpack updates. |
| `sync-automodpack-version` | `true` | Updates or downgrades AutoModpack to match the version running on the server. |
| `sync-versions` | `true` | Lets supported launchers switch to the server's Minecraft and loader versions. |
| `play-music` | `true` | Plays music while a download is running in-game. |
| `show-modpack-settings-button` | `true` | Shows the Modpacks button on the multiplayer screen. |
| `pinned-mod-ids` | `[]` | Mod IDs that should load from the player's own `mods` folder instead of the managed copy. A pin can make the pack fail, so use it carefully. |

Players must restart Minecraft after changing settings that affect loading.

For the latest syntax and advanced examples, see AutoModpack's [server
configuration](https://github.com/Skidamek/AutoModpack/blob/main/docs/configuration/server-config.mdx),
[client configuration](https://github.com/Skidamek/AutoModpack/blob/main/docs/configuration/client-config.mdx),
and [modpack content](https://github.com/Skidamek/AutoModpack/blob/main/docs/pack-content.mdx)
documentation.

