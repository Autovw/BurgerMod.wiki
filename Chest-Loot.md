### Chest Loot (Burger Mod 2.7.0 and higher)

Some items from this mod also have a chance of generating in vanilla chests. \
For example: there's a 25% chance a [Golden Beef Burger](https://github.com/Autovw/BurgerMod/wiki/Golden-Burgers) will generate in a [Dungeon chest](https://minecraft.fandom.com/wiki/Dungeon#Loot).

### 🔧 Configuration
Check your mod version before reading.

#### Burger Mod 2.7.x and 2.8.x
In Burger Mod versions 2.7.0 and 2.8.0 it is possible to overwrite the loot modifiers using a datapack.
This way you can change the item, the spawn chances and the amount that will generate.
For instructions view Forge's documentation: [Global Loot Modifiers](https://docs.minecraftforge.net/en/1.18.x/resources/server/glm/).

#### Burger Mod 2.9.x
It is not possible to change the loot drops provided by the mod.
An option exists to disable all loot generation (from Burger Mod), however.
This option can be found in the **common** config.

#### Burger Mod 2.10.0 and above
As of version 2.10.0 it is possible again to modify the individual drops added by this mod, using a datapack.
<details>
    <summary><b>Click to see example</b></summary>
    <pre class="highlight highlight-source-json notranslate">
{
  "type": "burgermod:loot_addition_modifier",
  "additions": [
    {
      "chance": 0.1,
      "item": "burgermod:enchanted_golden_burger",
      "max": 1,
      "min": 1,
      "target": "minecraft:chests/bastion_treasure"
    }
}
    </pre>
</details>

***

### Loot

| [Chest](https://minecraft.fandom.com/wiki/Chest_loot)                                               | Item                           | Chance | Min. amount | Max. amount |
|-----------------------------------------------------------------------------------------------------|--------------------------------|--------|-------------|-------------|
| [Village Plains House](https://minecraft.fandom.com/wiki/Village/Loot#Plain_House)                  | Fries                          | 100%   | 0           | 2           |
| [Village Snowy House](https://minecraft.fandom.com/wiki/Village/Loot#Snowy_House)                   | Hotdog                         | 100%   | 0           | 3           |
| [Village Butcher Shop](https://minecraft.fandom.com/wiki/Village/Loot#Butcher_Shop)                 | Cooked Chicken Nugget          | 100%   | 2           | 5           |
| [Village Fisher Cottage](https://minecraft.fandom.com/wiki/Village/Loot#Fisher_Cottage)             | Cod Burger with Egg            | 100%   | 0           | 1           |
| [Village Fisher Cottage](https://minecraft.fandom.com/wiki/Village/Loot#Fisher_Cottage)             | Salmon Burger with Egg         | 100%   | 0           | 1           |
| [Igloo Chest](https://minecraft.fandom.com/wiki/Igloo#Loot)                                         | Pork Burger with Cheese        | 100%   | 0           | 1           |
| [Dungeon Chest](https://minecraft.fandom.com/wiki/Dungeon#Loot)                                     | Raw Scrambled Egg              | 100%   | 1           | 2           |
| [Dungeon Chest](https://minecraft.fandom.com/wiki/Dungeon#Loot)                                     | Golden Beef Burger             | 25%    | 1           | 1           |
| [Woodland Mansion](https://minecraft.fandom.com/wiki/Woodland_Mansion#Loot)                         | Cooked Champignons             | 100%   | 0           | 4           |
| [Woodland Mansion](https://minecraft.fandom.com/wiki/Woodland_Mansion#Loot)                         | Mutton Burger with Champignons | 100%   | 0           | 1           |
| [Trial Chambers (Supply)](https://minecraft.wiki/w/Trial_Chambers)                                  | Fries                          | 30%    | 1           | 3           |
| [Trial Chambers (Supply)](https://minecraft.wiki/w/Trial_Chambers)                                  | Cheese                         | 30%    | 1           | 4           |
| [Trial Chambers (Supply)](https://minecraft.wiki/w/Trial_Chambers)                                  | Salmon Cheese Burger           | 15%    | 1           | 1           |
| [Trial Chambers (Intersection Barrel)](https://minecraft.wiki/w/Trial_Chambers)                     | Fries                          | 40%    | 1           | 5           |
| [Trial Chambers (Intersection Barrel)](https://minecraft.wiki/w/Trial_Chambers)                     | Golden Cod Burger              | 20%    | 1           | 1           |
| [Trial Chambers (Ominous Reward)](https://minecraft.wiki/w/Trial_Chambers)                          | Golden Cod Burger              | 15%    | 1           | 1           |
| [Trial Chambers (Ominous Reward)](https://minecraft.wiki/w/Trial_Chambers)                          | Enchanted Golden Burger        | 10%    | 1           | 1           |
| [Desert Pyramid](https://minecraft.fandom.com/wiki/Desert_pyramid#Loot)                             | Golden Mutton Burger           | 10%    | 1           | 1           |
| [Ruined Portal](https://minecraft.fandom.com/wiki/Ruined_Portal#Loot)                               | Golden Pork Burger             | 15%    | 1           | 1           |
| [Bastion Remnant (Generic)](https://minecraft.fandom.com/wiki/Bastion_Remnant#Generic)              | Golden Salmon Burger           | 10%    | 1           | 1           |
| [Bastion Remnant (Hoglin Stable)](https://minecraft.fandom.com/wiki/Bastion_Remnant#Hoglin_stables) | Golden Chicken Burger          | 15%    | 1           | 1           |
| [Bastion Remnant (Treasure)](https://minecraft.fandom.com/wiki/Bastion_Remnant#Treasure)            | Golden Pork Burger             | 40%    | 1           | 1           |
| [Bastion Remnant (Treasure)](https://minecraft.fandom.com/wiki/Bastion_Remnant#Treasure)            | Enchanted Golden Burger        | 10%    | 1           | 1           |
| [Ancient City](https://minecraft.fandom.com/wiki/Ancient_City#Loot)                                 | Enchanted Golden Burger        | 12.5%  | 1           | 1           |

***

> This page was last updated on 3 Dec 2024. The latest version as of writing is **2.10.1**.
