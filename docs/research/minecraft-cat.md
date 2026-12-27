# Minecraft 1.21.1's cat

Topic 23. Read from the game itself on 2026-12-27: the 1.21.1 client jar that Mojang
publishes [1], decompiled for reading only with Mojang's own name mappings [2]. Class names are
Mojang's. Nothing of the code, textures or sounds may be copied into the mod: this page holds
facts and numbers.

## Size

| | Value |
|---|---|
| Hitbox | 0.6 wide × 0.7 high (blocks), eye height 0.35; the wolf is 0.6 × 0.85 (`EntityType`) |
| Drawn scale | the ocelot model at 0.8 (`CatRenderer`) |
| Back height as drawn | 10 px × 0.8 = 8 px = 0.5 block |
| Trunk length as drawn | 16 px × 0.8 = 12.8 px = 0.8 block |
| Baby | body at half size; the head at 0.75, so a kitten looks big-headed (`AgeableListModel`) |

A block is 1 m, so the drawn cat is about twice life size: see
[proportions](proportions.md).

## Model

One mesh, `OcelotModel.createBodyMesh`, on a 64 × 32 texture; the cat shares it with the ocelot.
Sizes in model pixels before the 0.8 scale.

| Part | Box (width × height × length) | Notes |
|---|---|---|
| Head | 5 × 4 × 5 | plus a nose box 3 × 2 × 2 that shows 1 px in front of the face |
| Ears (2) | 1 × 1 × 2 | fixed to the head, no animation of their own |
| Body | 4 × 6 × 16 | one box; back at 10 px above ground, belly at 4 px |
| Tail | two boxes 1 × 1 × 8 | 16 px in all, as long as the trunk |
| Front legs (2) | 2 × 10 × 2 | overlap the body; 4 px show below the belly |
| Hind legs (2) | 2 × 6 × 2 | |
| Collar | the same mesh, 0.01 px larger | separate texture, tinted by dye |

There are 11 coats, all on that mesh: tabby, black, red, siamese, british_shorthair, calico,
persian, ragdoll, white, jellie, all_black. So the game already has a "siamese", a "persian"
and a "british_shorthair", which differ only in colour; the mod's versions must differ in shape.

## Animation

Set in code (`OcelotModel`, `CatModel`), not in animation files.

- **Walk:** legs swing on a cosine; diagonal legs move together (a trot, though a real cat's
  walk moves the legs of one side one after the other: see
  [anatomy](anatomy-senses-behaviour.md)).
- **Sprint:** the two front legs almost together, then the two hind legs, tail straight back.
- **Crouch** (stalking or being tempted): body 1 px and head 2 px lower, tail level.
- **Sit:** body tilted 45°, hind legs forward, tail on the ground.
- **Lie on a bed:** rolled on its side with an eased transition; the tail follows more slowly.
- **Relax beside the sleeping owner:** head raised by about 33°.

## Stats

| | Value |
|---|---|
| Health | 10 (5 hearts) |
| Movement speed | 0.3; ×0.6 tempted (crouching), ×0.8 walking, ×1.33 sprinting |
| Attack damage | 3 |
| Fall damage | none: `cat` is in the entity tag `fall_damage_immune` |
| Food (`cat_food` tag) | raw cod, raw salmon; heals by the food's nutrition |
| Drops | 0 to 2 string |
| Growing up | 24,000 ticks (20 minutes); parents wait 6,000 ticks (5 minutes) |

## Behaviour

- **Taming:** 1 in 3 chance per fish. The cat then sits. An untamed one flees players within 16
  blocks, unless tempted by fish and approached gently.
- **Orders:** sit or stand by right-click; dye changes the collar. Otherwise follows the
  owner from 10 blocks away down to 5, teleporting when left behind.
- **By itself, once tamed:** sits on closed chests, lit furnaces and the foot of beds; lies on beds.
- **Morning gift:** the owner sleeps through the night with the cat within 10 blocks and free to
  move; 70% chance of one of rabbit hide, rabbit's foot, raw chicken, feather, rotten flesh,
  string (weight 10 each) or phantom membrane (weight 2).
- **Hunting:** untamed cats attack rabbits and baby turtles; tamed ones don't look for prey.
- **Creepers** keep 6 blocks away from cats and ocelots.
- **Phantoms** don't swoop with a cat within 16 blocks; they look every 20 ticks and every cat
  found hisses. The hiss is played nowhere else in the cat's code.
- **Kittens:** both parents tame and of the same Java class; the coat is one parent's at random,
  and so is the collar colour.

## Spawning

Cats are in no biome's spawn list. A separate `CatSpawner` tries once every 1,200 ticks (1
minute), 8 to 31 blocks from one random player on each horizontal axis:

- **village:** more than 4 occupied beds within 48 blocks and fewer than 5 cats there;
- **swamp hut:** no cat within 16 blocks; always the all-black coat, and it never despawns. The
  hut also gets one when it is generated.

Villages can also be built with cats in place. The all-black coat is otherwise only
drawn during a full moon. An untamed cat may despawn once it is 2,400 ticks (2 minutes) old.
For comparison, ocelots do use biome spawn lists: `jungle` and `bamboo_jungle`.

## Sounds

31 files, 0.7 MB in all, 14 to 93 KB each. This is the set the mod has to replace with real recordings:

| Event | Files | Played when |
|---|---|---|
| ambient | 4 | tamed, at intervals; 1 time in 4 `purreow` instead |
| stray_ambient | 4 | untamed |
| purreow | 2 | tamed |
| purr | 3 | in love; every 5 ticks while lying or relaxing |
| beg_for_food | 3 | untamed and tempted, every 5 seconds |
| eat | 2 | being fed |
| hiss | 3 | phantoms near |
| hurt / death | 3 | death is the hurt files at 0.9 pitch |

The other 7 files are the ocelot's.

## What this means for the mod

- **Extending `Cat` brings creeper and phantom fear for free**: both look for the Java class,
  subclasses included. So does the village spawner's limit of 5: the mod's cats near a village
  would use up places of Minecraft's own.
- **Kittens of two breeds need all breeds to share one Java class.** `Animal.canMate` compares
  classes, not entity types. One class with an entity type per breed also fits "a new breed needs no Java".
  A breed and a Minecraft cat can't mate that way unless we override it.
- **Fall damage immunity is a tag**, so each breed adds itself to `fall_damage_immune`. That is also a place to make a
  breed weaker or stronger.
- **Natural spawning is ours to add:** NeoForge's `neoforge:add_spawns` biome modifier is a data
  file per breed, and each entity type must also register a spawn placement [3].
- **Sound files must be mono**, or they don't get quieter with distance [4].
- **Despawning after 2 minutes** would suit neither rare breeds nor the spawn test: decide it when
  building spawning.
- The walk animation, the still ears and the single body box are where a better cat shows most.

## Sources

- [1] Mojang version manifest, 1.21.1 client jar and asset index, accessed 2026-12-27,
  https://piston-meta.mojang.com/mc/game/version_manifest_v2.json. Classes read: `Cat`,
  `OcelotModel`, `CatModel`, `CatRenderer`, `AgeableListModel`, `EntityType`, `CatSpawner`,
  `CatVariant`, `CatSitOnBlockGoal`, `CatLieOnBedGoal`, `Creeper`, `Phantom`, `Animal`,
  `AgeableMob`, `SwampHutPiece`; plus the tags, loot tables, biomes and `sounds.json`.
- [2] Mojang's 1.21.1 client mappings, from the same manifest.
- [3] NeoForge 1.21.1 docs, Biome Modifiers,
  https://docs.neoforged.net/docs/1.21.1/worldgen/biomemodifier, accessed 2026-12-27.
- [4] NeoForge 1.21.1 docs, Sounds, https://docs.neoforged.net/docs/1.21.1/resources/client/sounds,
  accessed 2026-12-27.
