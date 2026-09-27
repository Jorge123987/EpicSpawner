# ⚡ EpicSpawner 2.0.0 Wiki

Welcome to the official documentation for **EpicSpawner 2.0.0**, developed by **JorgeDev Studios**.

EpicSpawner is a configurable spawner management system designed to give server owners control over their spawner economy while keeping the experience simple for players.

The plugin combines a built-in spawner shop, selling system, Silk Touch support, spawner stacking, chunk limits, individual spawner configuration, economy integration, holograms, persistent data and multi-language support.

---

# 📖 Table of Contents

1. About EpicSpawner
2. Requirements
3. Installation
4. First Start
5. Player Experience
6. Main Menu
7. Spawner Shop
8. Selling Spawners
9. Individual Spawner Configuration
10. Silk Touch
11. Spawner Stacking
12. Chunk Limits
13. Spawn Configuration
14. Economy
15. Rarity & Stars
16. Holograms
17. Languages
18. Data & Persistence
19. Commands
20. Permissions
21. Administration
22. Recommended Setup
23. Troubleshooting
24. Updating EpicSpawner

---

# 1. 🧩 About EpicSpawner

EpicSpawner is designed to manage the complete lifecycle of a server spawner:

**Buy → Place → Use → Collect → Sell**

Instead of requiring several unrelated systems just to manage spawners, EpicSpawner provides a centralized solution.

It is suitable for server styles such as:

- Survival
- Survival OP
- SkyBlock
- Prison
- Economy
- Custom progression servers

EpicSpawner 2.0.0 currently contains **54 configured spawner definitions**.

Each spawner can have its own characteristics instead of forcing every mob to use identical settings.

---

# 2. 📦 Requirements

## Required

### Vault

EpicSpawner uses **Vault** as its economy bridge.

You also need a Vault-compatible economy provider.

For example, if your server uses EssentialsX Economy, Vault can allow EpicSpawner to interact with that balance.

Without a working economy provider, Shop and Sell functionality may not work correctly.

## Optional

### PlaceholderAPI

PlaceholderAPI integration is optional.

EpicSpawner does not require PlaceholderAPI for its core spawner, Shop or Sell functionality.

---

# 3. 🚀 Installation

Installing EpicSpawner is simple.

### Step 1

Install **Vault** and make sure your server has a compatible economy provider.

### Step 2

Optionally install **PlaceholderAPI** if you need its supported integration.

### Step 3

Place:

`EpicSpawner-2.0.0.jar`

inside:

`/plugins/`

### Step 4

Start or restart the server.

A complete restart is recommended for the first installation.

### Step 5

EpicSpawner will generate its configuration and data files.

### Step 6

Review the generated configuration before opening the server to players.

In particular, check:

- Spawner prices
- Sell values
- Enabled spawners
- Chunk limits
- Stack settings
- Spawn settings
- Shop configuration
- Languages
- Holograms

---

# 4. 🔧 First Start

After installing EpicSpawner, check your server console.

EpicSpawner should load its:

- Spawner definitions
- Languages
- Economy integration
- Saved spawner data
- Configuration files

If Vault is installed correctly, EpicSpawner should detect the server economy during startup.

Before allowing players to use the system, test:

`/es`

`/es shop`

`/es sell`

Then purchase a test spawner, place it, test its spawning behavior, break it using the configured Silk Touch requirements and verify the configured chunk limits.

---

# 5. 👤 Player Experience

EpicSpawner intentionally keeps the normal player experience simple.

Players do not need access to all of the plugin's technical or administrative information.

The normal gameplay flow is:

### 1. Open EpicSpawner

`/es`

### 2. Browse the Shop

`/es shop`

### 3. Purchase a spawner

The required money is taken from the player's economy balance.

### 4. Place the spawner

EpicSpawner handles it according to your server configuration.

### 5. Use the spawner

The spawner follows its configured spawning and limit rules.

### 6. Collect it

If permitted, the player can collect the spawner using the configured Silk Touch mechanics.

### 7. Sell it

Players can use:

`/es sell`

to access the selling system.

---

# 6. 🖥 Main Menu

The main player menu is opened with:

`/es`

The 2.0.0 player interface is intentionally focused on the two primary actions:

## 🛒 Shop

Browse and purchase available spawners.

## 💰 Sell

Access the spawner selling system.

Technical server information and administrative controls should not be part of the normal player menu.

This keeps EpicSpawner easier to understand and avoids exposing unnecessary server information.

---

# 7. 🛒 Spawner Shop

Open the shop using:

`/es shop`

EpicSpawner includes its own graphical spawner shop.

The Shop can provide players with information such as:

- Spawner name
- Rarity
- Stars
- Description
- Price
- Purchase controls

Spawner descriptions in 2.0.0 were redesigned to be more useful.

Instead of simply showing a mob name, descriptions can explain the general purpose of that spawner.

For example, a spawner may be useful for:

- Experience
- Bones
- Arrows
- Iron
- Nether resources
- Mob drops
- Advanced farms

This helps players understand what they are purchasing.

## Purchase quantities

The GUI can provide different purchase quantities through its configured click actions.

Always review your Shop configuration before releasing the plugin to players.

Make sure that expensive or special spawners have appropriate prices for your economy.

---

# 8. 💰 Selling Spawners

EpicSpawner includes a dedicated selling system.

Use:

`/es sell`

The selling system allows supported EpicSpawner spawners to be converted back into server currency according to your configuration.

This creates an economy cycle:

**Money → Spawner → Resources → Spawner Sale → Money**

Server owners should carefully balance purchase and sale values.

If the sell value is too close to or greater than the purchase price, players may be able to exploit the economy.

### Recommended practice

Always test:

1. Purchase price
2. Sell price
3. Quantity
4. Economy balance before purchase
5. Economy balance after purchase
6. Economy balance after selling

before releasing a new Shop configuration.

---

# 9. 👾 Individual Spawner Configuration

EpicSpawner 2.0.0 includes **54 spawner definitions**.

Spawner types can be configured individually.

This is important because a common mob should not necessarily have the same value or behavior as a rare or advanced mob.

For each spawner, review the available configuration carefully.

Depending on the setting, this may control information or behavior such as:

- Availability
- Description
- Rarity
- Stars
- Economy value
- Spawning behavior
- Limits
- Other per-spawner options

Do not assume that changing one spawner automatically changes all other spawners.

This allows you to create your own progression system.

For example:

**Common Spawners → Better Spawners → Rare Spawners → End-game Spawners**

---

# 10. ⛏ Silk Touch

EpicSpawner supports collecting spawners through Silk Touch mechanics.

This allows server owners to make spawners valuable items instead of blocks that can always be moved freely.

Before releasing your server, test the following:

### Without Silk Touch

Attempt to break a configured spawner.

Verify that the result matches your configuration.

### With Silk Touch

Break the same spawner using the required Silk Touch tool.

Verify that the correct spawner is received.

### Place it again

Place the obtained spawner and confirm that EpicSpawner recognizes it correctly.

This complete test is more useful than testing only the block-breaking event.

---

# 11. 📦 Spawner Stacking

EpicSpawner supports spawner stacking.

Instead of requiring every spawner to exist as a separate physical block, multiple spawners can be represented as a stack according to your configuration.

This is particularly useful on:

- Survival OP servers
- Large economy servers
- Large player farms
- Servers with expensive end-game spawners

Stacking can also help reduce the number of physical spawner blocks players need to place.

## Important

Spawner stacking should always be tested together with:

- Chunk limits
- Spawn amount
- Spawn behavior
- Holograms
- Breaking
- Selling

A stack of spawners can have a much larger economic and performance impact than a single spawner.

---

# 12. 🧱 Chunk Limits

One of EpicSpawner's important server-management features is its chunk limit system.

A Minecraft chunk is a 16×16 block area.

EpicSpawner can restrict how many configured spawners are allowed within a chunk according to your settings.

This helps prevent situations where a player attempts to concentrate excessive numbers of spawners in one location.

When the configured limit is reached, placement can be prevented.

## Why use chunk limits?

Chunk limits are useful for:

- Controlling large farms
- Economy balancing
- Preventing excessive spawner concentration
- Helping control entity generation
- Protecting server performance

## Choosing a limit

There is no perfect limit for every Minecraft server.

A small server may need strict limits.

A powerful Survival OP server may intentionally allow larger farms.

Test your limits using real farms before deciding what is appropriate for your server.

---

# 13. ⚡ Spawn Configuration

Spawner behavior should be configured carefully.

EpicSpawner provides configuration intended to give administrators more control over how their spawner system behaves.

When adjusting spawning settings, avoid changing many values dramatically at the same time.

Test changes gradually.

Pay particular attention to settings related to:

- Spawn frequency
- Spawn quantity
- Nearby entities
- Stacked spawners
- Chunk limits

A configuration that works perfectly with 5 players may behave very differently with 50 players running large farms simultaneously.

EpicSpawner provides tools to control the spawner system, but it does not replace normal Paper/server optimization.

---

# 14. 💳 Economy

EpicSpawner uses **Vault** for economy integration.

This means EpicSpawner does not need to create a completely separate currency.

The Shop and Sell systems can interact with your existing server economy through Vault.

## Economy checklist

Before opening your server:

- Confirm Vault loads successfully
- Confirm an economy provider is detected
- Test buying one inexpensive spawner
- Verify money is removed
- Test insufficient funds
- Test selling
- Verify money is added
- Test large quantities
- Check for possible buy/sell exploits

Economy testing is especially important after changing prices.

---

# 15. ⭐ Rarity & Stars

EpicSpawner can visually classify spawners using stars.

For example:

`★`

`★★`

`★★★`

`★★★★`

`★★★★★`

Stars can be used to represent your own progression or rarity system.

For example:

`★` — Common

`★★` — Uncommon

`★★★` — Rare

`★★★★` — Very Rare

`★★★★★` — Special / End Game

These names are only an example of how a server owner could organize progression. Your server can use its own interpretation.

Stars can help players quickly understand that two spawners may have very different values.

---

# 16. ✨ Holograms

EpicSpawner includes configurable hologram functionality.

Holograms can provide information around placed spawners without requiring the player to constantly open a menu.

When configuring holograms, keep them short and readable.

Too many hologram lines can make large farms visually cluttered.

After changing hologram settings, test:

- One spawner
- Multiple nearby spawners
- Stacked spawners
- Server restart
- Breaking and replacing the spawner

---

# 17. 🌍 Languages

EpicSpawner 2.0.0 includes three language sets:

🇺🇸 **English**

🇪🇸 **Spanish**

🇧🇷 **Portuguese**

Players can use the supported language system when permitted by the server.

Language files allow server owners to customize player-facing messages without changing Java code.

## Important

When editing language files:

- Keep required formatting intact
- Do not remove placeholders used by a message
- Keep YAML indentation correct
- Avoid tabs
- Save a backup before large edits

Incorrect YAML formatting can prevent a configuration file from loading.

---

# 18. 💾 Data & Persistence

EpicSpawner stores information about registered/placed spawners so the system can restore relevant data after a restart.

Do not manually edit persistent spawner data while the server is running unless you fully understand the format being used.

## Recommended backup

Before:

- Updating EpicSpawner
- Changing large configurations
- Migrating servers
- Resetting worlds
- Manually editing stored spawner information

back up the complete EpicSpawner data folder.

Never delete the data folder simply because you are replacing the EpicSpawner JAR during a normal update.

---

# 19. ⌨️ Commands

The primary command is:

`/epicspawner`

Short alias:

`/es`

## Player Commands

### `/es`

Opens the main EpicSpawner menu.

### `/es shop`

Opens the spawner Shop.

### `/es sell`

Opens the spawner selling interface.

### `/es language`

Accesses the supported language functionality.

## Administrative Commands

EpicSpawner also contains administrative functionality for managing the plugin.

Administrative commands should only be given to trusted server staff.

Because permissions and available administrative functionality may change between releases, server owners should verify the command definitions included with their installed version before granting staff permissions.

---

# 20. 🔑 Permissions

EpicSpawner separates normal player access from administrative access.

Player permissions should only provide the functionality that players actually need.

Administrative permissions should be restricted to trusted staff.

Common permission areas include:

- Plugin usage
- Shop access
- Sell access
- Language access
- Administration
- Reload functionality
- Spawner management
- Limit management
- Bypass functionality

## Security recommendation

Do not give broad administrative permissions to regular players.

If you use LuckPerms or another permissions plugin, create separate groups such as:

**default**

Player features only.

**moderator**

Only moderation functionality that is actually required.

**admin**

Administrative EpicSpawner functionality.

Never give a permission simply because you are unsure what it does.

---

# 21. 🛠 Administration

EpicSpawner's player interface and administration should be treated as separate systems.

Players primarily need:

**Shop + Sell + Spawner gameplay**

Administrators need access to configuration and management tools.

This separation keeps the player experience simple and reduces unnecessary exposure of technical information.

Information such as server performance statistics should not normally be exposed to ordinary players.

---

# 22. ✅ Recommended Server Setup

For a new installation, configure EpicSpawner in this order:

### Step 1 — Economy

Make sure Vault and your economy provider work.

### Step 2 — Spawners

Choose which spawners should be available.

### Step 3 — Prices

Set purchase and sale values.

### Step 4 — Rarity

Organize spawners using your desired star progression.

### Step 5 — Chunk Limits

Decide how many spawners your server should allow in a chunk.

### Step 6 — Stacking

Configure stack behavior for your economy.

### Step 7 — Spawning

Balance spawn behavior and entity generation.

### Step 8 — Shop

Review every Shop category and product.

### Step 9 — Languages

Customize player-facing messages if necessary.

### Step 10 — Testing

Test the complete lifecycle:

**Buy → Place → Spawn → Stack → Break → Replace → Sell → Restart**

Only after completing this test should you consider the configuration ready for normal players.

---

# 23. 🔍 Troubleshooting

## The Shop does not work

Check:

- Vault is installed
- Your economy plugin is running
- EpicSpawner detects the economy
- The player has the required access
- The selected spawner is enabled/configured

---

## A player cannot buy a spawner

Check:

- Player balance
- Spawner price
- Shop availability
- Permissions
- Economy integration

---

## A spawner cannot be placed

Check:

- Chunk limit
- Spawner configuration
- Stack configuration
- Region protection plugins
- Player permissions

Remember that protection plugins such as WorldGuard or ProtectionStones can independently prevent block placement.

---

## Silk Touch does not work

Check:

- Tool enchantment
- Spawner configuration
- Player permissions
- Protection plugins
- Whether another plugin is intercepting block breaking

---

## Players cannot sell a spawner

Check:

- Whether the spawner is recognized by EpicSpawner
- Sell configuration
- Economy integration
- Permissions
- Whether the spawner was obtained/placed through the expected EpicSpawner workflow

---

## Spawners disappear after restart

Do not immediately delete or regenerate the EpicSpawner folder.

First check:

- Server shutdown logs
- EpicSpawner startup logs
- Stored spawner data
- World names
- Whether worlds were renamed or removed

Always make a backup before modifying persistent data.

---

## The server is lagging around large farms

Check:

- Number of active farms
- Spawners per chunk
- Stack configuration
- Spawn quantities
- Nearby mobs
- Other mob-management plugins
- Paper configuration
- Server hardware

EpicSpawner's limits can help control spawner usage, but overall Minecraft server performance depends on much more than one plugin.

---

# 24. 🔄 Updating EpicSpawner

Before updating:

### 1. Stop the server.

Do not replace the plugin while the server is running.

### 2. Back up the EpicSpawner folder.

Keep your configuration and persistent spawner information safe.

### 3. Replace only the JAR.

For a normal update, do not automatically delete your existing EpicSpawner data folder.

### 4. Start the server.

Check the console for errors.

### 5. Test the plugin.

Verify:

`/es`

`/es shop`

`/es sell`

Then test at least one existing placed spawner.

### 6. Review the changelog.

New versions may introduce new configuration options.

---

# ⚠️ Important Configuration Advice

EpicSpawner is highly configurable, but configuration freedom also means server owners should test their changes.

Avoid copying another server's configuration without understanding it.

A good configuration depends on:

- Server hardware
- Player count
- Economy
- Game mode
- Farm sizes
- Progression
- Other installed plugins

Always test major configuration changes on a development or test server when possible.

---

# ❤️ EpicSpawner 2.0.0

EpicSpawner 2.0.0 establishes the foundation for future EpicSpawner releases.

Its goal is to provide a system that is:

- Easy for players
- Configurable for administrators
- Economy-friendly
- Suitable for large spawner systems
- Organized
- Expandable through future updates

### Core philosophy

**Simple for players. Powerful for server owners.**

Developed by **JorgeDev Studios**.
