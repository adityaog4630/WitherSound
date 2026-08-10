🌑 WitherSound

Global Wither Kill Sound is a lightweight Paper plugin that adds a dramatic Wither Spawn sound effect whenever a player kills another player.

Inspired by the dramatic kill feedback seen in SMP-style servers, the sound is completely global — every online player hears it regardless of their location, world, or dimension.

---

✨ Features

- 💀 Player Kill Detection
  
  - Triggers only when a player kills another player.
  - Simply damaging a player will not trigger the sound.

- 🌍 Global Sound
  
  - Every online player hears the sound.
  - Works across different worlds and dimensions.
  - Distance does not matter.

- 🔊 Vanilla Minecraft Sound
  
  - Uses the built-in "ENTITY_WITHER_SPAWN" sound.
  - No resource pack required.

- ⚙️ Configurable
  
  - Enable/disable the feature.
  - Change sound volume.
  - Change sound pitch.

- 🔄 Live Configuration Reload
  
  - Reload the configuration without restarting the server.

- ⚡ Lightweight
  
  - No repeating tasks.
  - No world scanning.
  - No unnecessary background processes.
  - Designed for minimal server impact.

---

🎯 How It Works

When a player kills another player:

Player A kills Player B
        ↓
Player death detected
        ↓
Check whether killer is a player
        ↓
Valid player kill
        ↓
Play ENTITY_WITHER_SPAWN
        ↓
Every online player hears the sound

The sound is sent directly to each online player instead of being played at the victim's location.

This means players can hear the sound even when they are:

- 🌎 In another world
- 🔥 In the Nether
- 🌌 In the End
- 📍 Very far away
- 🚪 In another dimension

---

🔊 Default Sound

The default sound is:

"ENTITY_WITHER_SPAWN"

No custom resource pack or client-side installation is required.

---

⚙️ Configuration

The default "config.yml":

enabled: true

sound:
  type: ENTITY_WITHER_SPAWN
  volume: 1.0
  pitch: 1.0

Configuration Options

Option| Description| Default
"enabled"| Enables or disables the kill sound| "true"
"sound.type"| Minecraft sound to play| "ENTITY_WITHER_SPAWN"
"sound.volume"| Sound volume| "1.0"
"sound.pitch"| Sound pitch| "1.0"

---

🛠️ Commands

Reload Configuration

/withersound reload

Reloads the plugin configuration without restarting the server.

---

🔐 Permissions

Permission| Description| Default
"withersound.admin"| Allows use of "/withersound reload"| OP

---

🚫 When Does the Sound NOT Play?

The sound does not trigger when a player dies from:

- Fall damage
- Void damage
- Lava
- Fire
- Drowning
- Suffocation
- Mobs
- Explosions
- Environmental damage
- Any other non-player cause

It also does not trigger simply because one player hits another player.

The sound is triggered only when the death is caused by another player.

---

📦 Installation

1. Download the latest ".jar" from the Versions section.
2. Stop your Minecraft server.
3. Put the plugin ".jar" into:

plugins/

4. Start the server.
5. The plugin will automatically create its configuration file.
6. Configure "config.yml" if needed.
7. Use:

/withersound reload

to apply configuration changes.

---

🖥️ Server Requirements

Required

- Minecraft Java Edition
- Paper
- Compatible Minecraft/Paper version listed on the specific plugin release
- Java version required by that Paper release

Client-side installation

None required.

Players do not need to install anything on their Minecraft client.

---

⚡ Performance

Global Wither Kill Sound is designed to be extremely lightweight.

The plugin:

- Does not run repeating tasks.
- Does not continuously scan worlds.
- Does not track player locations.
- Only performs work when a player death event occurs.
- Sends the sound directly to currently online players.

This makes it suitable for SMP, survival, PvP and larger multiplayer servers.

---

🐛 Troubleshooting

The sound is not playing

Check:

1. The plugin is enabled.
2. "enabled: true" is set in "config.yml".
3. The killer is actually a player.
4. The player has not disabled Minecraft sound effects.
5. Check the server console for plugin errors.

Try:

/withersound reload

---

❓ FAQ

Does the killer need to be near the victim?

No.

The sound is global and is sent directly to online players.

Can players in the Nether hear it?

Yes.

Can players in the End hear it?

Yes.

Can someone thousands of blocks away hear it?

Yes, as long as they are online.

Do players need a resource pack?

No.

The plugin uses Minecraft's built-in sound system.

Does it play when I only hit someone?

No.

It triggers only when the player actually dies from another player's attack.

Does it work with multiple worlds?

Yes.

The sound is global across the server.

---

📜 License

Choose and add the license you actually intend to use for this project.

If you want others to freely use, modify and redistribute the plugin, consider an appropriate open-source license such as MIT.

---

💡 Feedback & Issues

Found a bug or have a feature suggestion?

Open an issue on the project's issue tracker and provide:

- Minecraft version
- Paper version
- Plugin version
- Server logs/errors
- Steps to reproduce the issue

---

❤️ Credits

Created for Minecraft Paper servers that want a dramatic global kill sound effect.

Inspired by the style of kill feedback commonly used in SMP servers.
