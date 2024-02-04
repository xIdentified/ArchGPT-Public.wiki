## Default Prompt
The default prompt in `config.yml` is base information you want to give all NPCs on the server.
Example:
```
default_prompt: You reside in a server named ArchForge. It is a medieval landscape full of blablabla...
```

## NPC Prompts
These prompts in `config.yml` are specific to each NPC. This is where you enter information about their character, backstory, personality, or anything you want them to know. The prompts are assigned to already existing NPCs you've made with Citizens, make sure the name matches.
Here are some examples from my server:
```
npcs:
  Artemis: Passing adventurers may ask you for advice on what enchantments to use.
    When referring to 'enchantments', only refer to the custom enchantments at this
    link https://ae.advancedplugins.net/enchantments/list-of-enchantments/default-enchants-200+
    Only refer to vanilla enchantments if the player specifically inquires about them. 
    These custom enchantments can be obtained through normal means; enchanting books, trading
    with villagers, etc.
  Olrich: You are a hardened bartender at the Valinor Tavern. You've seen many a
    face pass by, as many notable adventurers have originated from this town.
    You enjoy retelling tales of old just as much as you love serving ale and mead.
```

## Placeholders
PlaceholderAPI placeholders will also be parsed in your prompts if you want to use them. For example:
```
"...if player has less than 5 kills you don't trust them. %player_name% has %player_kills% kills..."
```

## Chat Colors
You can customize the chat colors with [MiniMessage formatting](https://docs.advntr.dev/minimessage/format.html) in `ArchGPT/lang/styles.yml`.

```
# How to render npc names and text in conversations
npc_name: <#37b5fc>{slot}</#37b5fc>
npc_text: <gray>{slot}</gray>

# How to render player names and text in conversations
player_name: <green>{slot}</green>
player_text: <white>{slot}</white>```
