## Environmental Context

### Location Overview
NPCs are provided with detailed environmental context, allowing NPCs to share information about the player's surroundings. Here's a breakdown:

* **Time of Day**<br>
NPCs are aware of the time of day, offering descriptive responses based on the Minecraft day/night cycle. Whether it's early morning, a serene sunset, or the mysterious deep night, NPCs set the scene accordingly.

* **Weather Conditions**<br>
Recognizing the weather is a key feature. NPCs respond to different weather conditions, including thunderstorms, gentle snowfall, steady rain, or clear skies, adding atmospheric details to conversations.

* **Biome Recognition**<br>
NPCs identify the biome the player is in, providing vivid descriptions that capture the essence of each biome. From rugged badlands to lush jungles, NPCs paint a picture of the diverse landscapes in Minecraft.

* **Location Description**<br>
The NPCs take note of the player's specific location, considering whether they are outside, under the shade of trees, within a glass structure, or deep within the bowels of a cavern. The surroundings contribute to the narrative, enhancing the player's immersive experience.

* **Nearby Points of Interest**<br>
The plugin allows NPCs to mention notable landmarks in the player's world. NPCs share information about points of interest, creating a sense of history and culture within the Minecraft realm.

* **Nearby Entities**<br>
NPCs are aware of the presence of entities around the player. They describe the types and quantities of both hostile and peaceful creatures nearby, contributing to the overall ambiance of the environment.



## Player Related Context
The plugin provides NPCs with rich player-related context, making interactions on your server more immersive. 
Let's dive into the player-related context provided to NPCs:

* **Player Experience Overview**<br>
ArchGPT takes into account the player's experience on the server, offering tailored responses based on their gameplay history. Whether they're a fresh adventurer, a novice finding their way, an experienced wanderer, or a seasoned veteran, NPCs recognize and acknowledge the player's journey.

* **Health and Hunger Status**<br>
NPCs are aware of the player's physical condition. If a player bears scars from fierce battles or shows signs of hunger, NPCs reflect these details in their responses. This adds a layer of realism to the conversations, allowing NPCs to acknowledge the player's struggles and triumphs.

* **Armor and Equipment Insight**<br>
NPCs observe the player's protective gear and equipment. They recognize well-maintained, moderately used, or worn-out armor, providing a visual representation of the player's preparedness for challenges. Additionally, NPCs acknowledge the player's held item, noting whether it's imbued with enchantments.

* **MMOCore Integration (Optional)**<br>
If the MMOCore plugin is installed, ArchGPT seamlessly integrates with it to gather additional player context. This includes the player's class, level, and party status. NPCs recognize the player's chosen path, level of expertise, and whether they are part of a party, enriching conversations with context from the MMOCore plugin.


## Memory Context

### Overview
NPCs can recall and summarize past conversations with players while being conscious of token usage. Here's an overview of the memory-related context:

* **Conversation Inquiry Detection**<br>
The class includes a mechanism to detect when players inquire about past conversations. It recognizes keywords such as "earlier," "before," "previously," "past," or "you said," indicating a desire for a summary of prior interactions.

* **Conversation Summary Generation**<br>
When a player inquires about past conversations, the plugin retrieves relevant conversations from its data store. It then generates a concise summary, highlighting key sentences that contain significant keywords. The summary provides players with a quick recall of the context of their previous interactions with the NPC.

* **Keyword Extraction**<br>
To identify important keywords, the class analyzes past conversation texts, excluding common stop words. It counts the frequency of each word and selects the top keywords. These keywords play a crucial role in summarizing conversations by focusing on the most relevant content.
