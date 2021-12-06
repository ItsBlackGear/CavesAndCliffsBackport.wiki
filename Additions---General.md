### Music
   * Added new music to the Overworld (when playing in survival mode), distributed to the new biomes, and to the main menu.

       + By Lena Raine: "Stand Tall", "Left to Bloom", "One More Day", "Wending" and "Infinite Amethyst":
           - "Stand Tall" plays in the snowy slopes, jagged peaks, frozen peaks and stony peaks biomes, as well as the menu screen.
           - "Left to Bloom" plays in the meadow and lush caves biomes, as well as the menu screen.
           - "One More Day" plays in the meadow, snowy slopes and lush caves biomes, as well as the menu screen.
           - "Wending" plays in the grove, jagged peaks, stony peaks and dripstone caves biomes, as well as the menu screen.
           - "Infinite Amethyst" plays in the grove and dripstone caves biomes, as well as the menu screen.
       + By Kumi Tanioka (谷岡 久美): "Floating Dream", "Comforting Memories" and "An Ordinary Day":
           - "Floating Dream" plays in the jagged peaks and lush caves biomes.
           - "Comforting Memories" plays in the grove biome.
           - "An Ordinary Day" plays in the snowy slopes, dripstone caves and lush caves biomes.

### Particles
   * Added 13 new particle types: `dripping_dripstone_lava`, `dripping_dripstone_water`, `electric_spark`, `falling_dripstone_lava`, `falling_dripstone_water`, `falling_spore_blossom`, `glow`, `glow_squid_ink`, `scrape`, `snowflake`, `spore_blossom_air`, `wax_off` and `wax_on`.

### Tags
   * Added the `axolotl_always_hostiles` entity type tag.
       + Contains drowned, guardian and elder guardian.
       + Axolotls are always hostile towards entities in this tag.
   * Added the `axolotl_hunt_targets` entity type tag.
       + Contains tropical fish, pufferfish, salmon, cod, squid and glow squid.
       + Axolotls exhibit the cooldown-based "hunt" behavior towards entities in this tag.
   * Added the `axolotl_tempt_items` item tag.
       + Contains the bucket of tropical fish.
       + Items in this tag can be used to tempt axolotls.
   * Added the `candle_cakes` block tag.
       + Contains all 17 types of candle cake.
       + Blocks in this tag are considered candle cakes and can be lit if they have the lit block states set to false.
   * Added the `candles` block and item tags.
       + Contains all 17 types of candles.
       + Blocks in this tag are considered candles and can be lit if they have the lit, and waterlogged block states and both are false.
       + Cakes use this tag to determine if a candle item can be placed on it or not.
   * Added the `cave_vines` block tag.
       + Contains the cave vines body block and cave vines head block.
   * Added the `cluster_max_harvestables` item tag.
       + Contains all pickaxes.
   * Added the `crystal_sound_blocks` block tag.
       + Contains amethyst blocks and budding amethyst.
       + Blocks in this tag play the "amethyst block chime" sound repeatedly for a short amount of time after being stepped on, gradually decreasing in volume.
   * Added the `deepslate_ore_replaceables` block tag.
       + Contains deepslate and tuff.
   * Added the `dripstone_replaceable_blocks` block tag.
       + Contains the base_stone_overworld block tag and dirt.
       + Used in dripstone generation to determine what dripstone can replace and what pointed dripstone can generate on.
   * Added the `features_cannot_replace` block tag.
       + Contains bedrock, spawner, chest, and end portal frame.
   * Added the `freeze_hurts_extra_types` entity type tag.
       + Contains striders, blazes and magma cubes.
       + Entities in this tag take 5 times more damage from the freezing effect.
   * Added the `freeze_immune_entity_types` entity type tag.
       + Contains strays, polar bears, snow golems and withers.
       + Entities in this tag cannot be frozen.
   * Added the `freeze_immune_wearables` item tag.
       + Contains leather horse armor, leather boots, leather pants, leather tunic, and leather cap.
       + Having an item in this tag in an armor slot prevents entities from freezing.
   * Added the `geode_invalid_blocks` block tag.
       + Includes bedrock, water, lava, ice, packed ice, and blue ice.
   * Added the `inside_step_sound_block` block tag.
       + Contains snow and powder snow.
       + Blocks in this tag create snow stepping noises while the player walks in them.
   * Added the `lava_pool_stone_replaceables` block tag.
       + Includes the #features_cannot_replace block tag and the #leaves block tag.
   * Added the `lush_ground_replaceable` block tag.
       + Contains the #moss_replaceable block tag, clay, gravel and sand.
   * Added the `powder_snow_walkable_mobs` entity tag.
       + Contains foxes, rabbits, endermites, and silverfish.
       + Entities in this tag can walk on top of powder snow.
   * Added the `small_dripleaf_placeable` block tag.
       + Contains clay and moss blocks.
       + Small dripleaf can be placed on blocks in this tag.
   * Added the `snow` block tag.
       + Contains snow, snow blocks and powder snow.
       + Blocks in this tag turn blocks with a snowy variant below them (like grass) into said snow variant.
   * Added the `stone_ore_replaceables` block tag.
       + Contains stone, granite, diorite, and andesite.
   * Added the `glow_ink_sacs` entity type tag.
       + Contains CCB glow ink sacs and UA glowing ink sacs.