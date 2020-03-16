## Item.yml
You can create a list of items that randomly generate in chests that you have placed in your arena.

Example: (Default)
```
items:
  - "STONE_SWORD 1 x:5"
  - "GOLDEN_SWORD 1"
  - "MUSHROOM_STEW 1 x:2"
  - "STONE_HOE 1"
  - "LEATHER_HELMET 1 x:2"
  - "LEATHER_CHESTPLATE 1 x:2"
  - "LEATHER_LEGGINGS 1 x:2"
  - "IRON_HELMET 1 x:2"
  - "IRON_CHESTPLATE 1 x:2"
  - "IRON_LEGGINGS 1 x:2"
  - "IRON_BOOTS 1 x:2"
  - "BOW 1 x:3"
  - "ARROW 20 x:2"
  - "FISHING_ROD 1"
  - "COMPASS 1 name:&3Localizator lore:&7When_you_take:&7it_to_hand:&7shows_nearest_player"
  - "GOLDEN_HELMET 1"
  - "GOLDEN_CHESTPLATE 1"
  - "BONE 1 x:2"
  - "GOLDEN_LEGGINGS 1"
  - "GOLDEN_BOOTS 1"
  - "DIAMOND_SWORD 1 enchant:sharpness:1 name:&6Death_Dealer"
  - "GOLDEN_APPLE 1"
  - "CHAINMAIL_CHESTPLATE 1 x:1"
  - "CHAINMAIL_LEGGINGS 1 x:1"
  - "COOKIE 2 x:3"
  - "COOKED_BEEF 1 x:2"
  - "ENDER_PEARL 1 x:2"
  - "POTION:22 1 x:2"
  - "SPLASH_POTION:24 1 x:2"
  - "APPLE 2 x:5"
bonus:
  - "DIAMOND_SWORD 1 enchant:sharpness:5 name:&3Power_Sword"
  - "DIAMOND_CHESTPLATE 1 enchant:protection:3 name:&aLife_Saver"
```

### Setup
## **SETUP**:
### **ITEMS**:
- You can add items to this list, which will generate randomly in the chests within your arena.
- Supports items, stack size, names, lore, enchants, and chance  
--**ITEM** - Items must be minecraft data namespaced ids. [**HERE**](https://minecraft.gamepedia.com/Bedrock_Edition_data_values)<br> 
--**STACK SIZE** - This will be the amount in each stack.<br> 
--**NAME** - Supports color codes. Use underscores for spaces.  
--**LORE** - Supports color codes. Use underscores for spaces. Use colons to separate new lines of lore.   
--**ENCHANTS** - You can use Minecraft enchantment namespaces here you can also add the level of the enchantment.`enchant:sharpness:2`  
--**COLOR** - You can dye certain items including potions, tipped arrows and leather armor. Use the minecraft color names or RGB color codes. You can use these websites to get [**leather armor color codes**](https://minecraft.tools/en/armor.php)  
--**CHANCE** - The optional amount of times this item is added to the list `x:2` <-- means this item has 2 chances of being added to the list.   

**EX**:
```yaml
- DIAMOND_SWORD 1 name:&3Mr_Sharpy lore:&7Super_sharp_sword:&7Be_very_careful enchant:sharpness:2 x:2
- DIAMOND_SWORD 1
- DIAMOND_PICKAXE 1
```

### **BONUS**:
- Same as the items section, except will generate randomly in chests, trapped chests, shulker boxes and barrels.  

### **POTIONS** (as items):
- You can add potions to your item list, they are done in this fashion:
```
POTION:POTION_EFFECT_TYPE
```
--**POTION**: You can use **POTION**, **SPLASH_POTION** or **LINGERING_POTION**<br>
--**POTION_EFFECT_TYPE**: [**Minecraft Potion Effects Ids**](https://minecraft.gamepedia.com/Potion#Bedrock_Edition)   
**EXAMPLES:**
```yaml
  - "POTION:22 1 x:2"
  - "SPLASH_POTION:24 1 x:2"
```
