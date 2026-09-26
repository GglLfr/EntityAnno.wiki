> [!IMPORTANT]
> This page assumes you possess some minimal degree of knowledge of Java modding. If you don't, refer to these articles **`(TODO)`**:
> - Setting up a Mindustry Java mod **`(TODO)`**
> - Java core concepts **`(TODO)`**

# Preamble
Let's say that you want to create your own `UnitType`s in Mindustry with custom logic/behavior. Take a look at Mindustry's [`UnitTypes`](https://github.com/Anuken/Mindustry/blob/067c720a8817c1c9fb586c03898a7d948caaed56/core/src/mindustry/content/UnitTypes.java#L31-L95), which is where all unit types are defined. You will find something quite interesting:

> ```java
> //mech
> public static @EntityDef({Unitc.class, Mechc.class}) UnitType mace, dagger, crawler, fortress, scepter, reign, vela;
> 
> //legs
> public static @EntityDef({Unitc.class, Legsc.class}) UnitType corvus, atrax,
> merui, cleroi, anthicus,
> tecta, collaris;
> ```

If you've ever done (H)JSON modding, most likely you've written `type: mech` and `type: legs` (more definitions [here](https://github.com/Anuken/Mindustry/blob/067c720a8817c1c9fb586c03898a7d948caaed56/core/src/mindustry/mod/ContentParser.java#L886-L901)) to make mech and legs units.

Similarly in JS modding, this is done by setting `constructor` field to `() => MechUnit.create()` and `() => LegsUnit.create()`, or some `EntityMapping` shenanigans to create custom unit classes.

Notice that, however, **none of these** are present in _Vanilla code's_ `UnitTypes.java` source file. There is no setting `type` nor `constructor`. If you don't believe me, be my guest and Ctrl+F "constructor" in the code and ponder about the "0 matches" shown in your search bar. Instead, the only things remotely close to the notion of "mech units" and "legs units" are these funny-looking code:
> ```java
> //mech
> ... @EntityDef({Unitc.class, Mechc.class}) ...
>
> //legs
> ... @EntityDef({Unitc.class, Legsc.class}) ...
> ```

This `@EntityDef` thing is exactly that—it _**def**ines_ the _**entity** components_ used by the `UnitType`s in the game. Yes, these are some big words especially if you've just started Java modding or even programming Java in general; _please_ bear with me. We will walk these through and hopefully by the end of this guide you will have some knowledge of
- general Mindustry code structures;
- how Mindustry's block/unit/etc. type and entity classes work; and
- the general idea of how you can apply this for your mod.

---

# The "Entity"
> [!TIP]
> This section is not exclusive to Java—in fact, there is an entire paradigm often used in game development called [Entity Component System](https://en.wikipedia.org/wiki/Entity_component_system), or ECS for short.
> 
> Mindustry does not *actually* do "true" ECS, but it uses a design that is loosely based on it. Hence, many concepts from ECS will be brought over here. If you're an aspiring game developer, give ECS a good read!

> [!NOTE]
> Skip this section if you're already knowledgeable about "entity" vs "type" (e.g., `Building` vs `Block`, `Unit` vs `UnitType`).

First and foremost, we need to clarify what an "entity" even is.

Consider <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" />. You place one near your core, another behind your walls, and maybe another one in the launch zone waiting for imminent instant destruction. Notice that each <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" /> has its own "mind;" they can rotate independently with each other, shoot at their own targets, have their own individual health and ammo, and so on.

That is to say, each <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" /> that you placed is its own "entity," i.e. a **stateful construct** that live in the game map. When you place a <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" />, a new `Building` entity is created to hold the state of the block that you just placed. When you break the <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" />, or when it gets destroyed by enemies, the entity of that block is erased from the game map. This ensures that all <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" /> blocks are unique and different from each other...

...or are they really? Notice that, even though they're separate entities with their own states, they're all <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" />! Same maximum health, same ammo kinds, same tile size, so on and so forth. This is what a "type" is; a **stateless construct** that doesn't directly live in the world of Mindustry, but is often used as a common property for multiple entities.

This is the difference between "entity" and "type," and they're related in the sense that types are common properties shared by entities that otherwise have independent states. Think of types as common immutable blueprints/designs shared by entities of those types.

Some non-exhaustive class examples:
| Type | Entity |
|------|--------|
| `Block` | `Building` |
| `ItemTurret` | `ItemTurretBuild` |
| `UnitType` | `UnitEntity`, `MechUnit`, `LegsUnit`, etc. |
| `BasicBulletType`, `LaserBulletType`, etc. | `Bullet` |
| `Weather` | `WeatherState` |
| `Effect` | `EffectState` |

> [!TIP]
> It is completely okay to not be instantly able to tell the difference between entities and types right away. It will start making sense as you code your mod more and more.

# The "Component"
> [!NOTE]
> This section marks where things start getting more lengthy and technical. Even though "component" is an integral part of ECS, Mindustry diverges from traditional ECS approach significantly. This article deliberately steers in the direction of how things are done in Mindustry.
> 
> Minimal familiarity with Java syntax and the concept of `class`es is required.
> 
> The first half of this section is a prerequisite which is about inheritance; if you're already comfortable with that and are knowledgeable about how type and entity `class`es are written (at least in `Block`s), skip to [this](#composition-by-inheritance) section.

Now that we know what entities are, let's inspect them more.

Imagine a simple map, with your <img height="24" align="top" alt="core" src="https://github.com/user-attachments/assets/bca69d75-0bb2-4c20-a44b-e1c90ec857a3" /> protected by some <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" />s and <img height="24" align="top" alt="image" src="https://github.com/user-attachments/assets/2b98ed20-2d90-419a-b2d3-191f4f87bdb6" />s defending against some <img height="24" align="top" alt="dagger" src="https://github.com/user-attachments/assets/09dd364e-4971-40e4-8a32-6ab08d9efa68" />s and <img height="24" align="top" alt="flare" src="https://github.com/user-attachments/assets/060aa0b8-58c8-4e53-8c85-6ffdfa432cab" />s in the distance. By the time the enemy approaches, your turrets and the enemy units shoot bullets at each other. All the **buildings**, **units**, and **bullets** you're witnessing are entities. They have their own individual states and behaviors. However, while they are *different* individual entities, upon closer inspection we can notice that some entities are quite *similar* in behavior with each other; particularly,
- <img height="24" align="top" alt="core" src="https://github.com/user-attachments/assets/bca69d75-0bb2-4c20-a44b-e1c90ec857a3" />, <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" />, and <img height="24" align="top" alt="image" src="https://github.com/user-attachments/assets/2b98ed20-2d90-419a-b2d3-191f4f87bdb6" /> are stationary building entities;
  - <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" /> and <img height="24" align="top" alt="image" src="https://github.com/user-attachments/assets/2b98ed20-2d90-419a-b2d3-191f4f87bdb6" /> can shoot bullets and be controlled by the player;
- <img height="24" align="top" alt="dagger" src="https://github.com/user-attachments/assets/09dd364e-4971-40e4-8a32-6ab08d9efa68" /> and <img height="24" align="top" alt="flare" src="https://github.com/user-attachments/assets/060aa0b8-58c8-4e53-8c85-6ffdfa432cab" /> are mobile combat entities (albeit they maneuver differently; one walks while the other flies); and
- the bullets are ephemeral entities that damage other entities in opposing teams.

If you thought

> Well, this just means the **buildings** share the same type, just like the **units** and **bullets** as listed above.

then you would be correct, _to some degree_. To visualize and walk you through what Mindustry precisely does, let us

## Imagine developing Mindustry from scratch

In terms of type and entity `class`es, how would you program the behavior of our hypothetical scenario described earlier? For our purposes, the following code blocks are *pseudocode*, i.e., they're just imaginary code that we assume "just works" to get the point across.

Firstly, let's do the most basic and naïve approach of implementing entities by

### Writing type-entity class pair for everything

This would look similarly to
```java
//CoreBlock.java
public class CoreBlock{
    //some common properties like tile size, max health, max item capacity, etc.

    public class CoreEntity{
        //some individual properties like tile position, current health, current item amount, etc.
    }
}
```
and the same for the turret blocks, i.e. `class ItemTurretBlock` and `class ItemTurretEntity`. Same goes for mech units and flying units. Same goes for bullets, and you've most likely seen just how many bullet variants there are.

You can probably imagine how tedious this would get. It's not exactly efficient to write duplicated code for multiple things whose types share some common fields; e.g., all blocks have `size` and `health`, all units have `weapons`, all bullets have `damage`, so on and so forth. Is this really the best way of doing it?

**Thankfully, no!** Since we're programming with Java, we refer to the paradigm of [Object-Oriented Programming](https://en.wikipedia.org/wiki/Object-oriented_programming), or OOP for short, and use one core concept you must familiarize yourself with known as

### Inheritance

In layperson terms, inheritance allows you to create a _sub_-`class` that has all the properties of a _super_-`class`. Again, _please_ bear with me. Think of inheritance as an "_is a_" relationship. For starters, let's think of how some contents can be described using inheritance. An item turret (e.g. <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" />) can be described by listing its properties from the most niche to the most common as following:
1. `ItemTurret`, a turret block that consumes items to shoot bullets;
2. `Turret`, a block which can target other entities;
3. `Block`, one of the most fundamental content type in the game, i.e. the things you build and destroy in the map; and
4. `UnlockableContent`, common ancestor `class` that is inherited by all contents that are shown in your Core Database.

This means an `ItemTurret` "_is a_" `Turret`, which itself "_is a_" `Block`, which itself "_is a_" `UnlockableContent`.

> [!NOTE]
> Many `class`es are skipped for simplicity, so you will find a different inheritance chain if you inspect Mindustry's code yourself.

In terms of code, we can describe each item in the list as a `class` that `extends` the next item in the list. Let's cross-reference this by looking at a (trimmed) snippet of the [`ItemTurret`](https://github.com/Anuken/Mindustry/blob/663b0b87373707c1155f17e6f911ce75d1a29959/core/src/mindustry/world/blocks/defense/turrets/ItemTurret.java#L23) source code:
```java
//ItemTurret.java
public class ItemTurret extends Turret{
    public ObjectMap<Item, BulletType> ammoTypes = new OrderedMap<>();

    //(trimmed) some methods that affect turrets globally
    //          e.g., how database stats and UI bars are displayed

    public class ItemTurretBuild extends TurretBuild{
        //(trimmed) some methods that affect turret entities individually
        //          e.g., how items are accepted by the entity and dispensed as bullets
    }
}
```

Notice how `ItemTurret` is the subclass inheriting the superclass `Turret`. This means all item turrets share common properties with generic turrets and, by extension, generic blocks. But, not all turrets are item turrets; subclasses like power turrets, liquid turrets, etc. also exist. To further strengthen this visualization, let's inspect some _real_ properties in some of these classes:
| Class | Field |
|-------|-------|
| `ItemTurret` | `ammoTypes` |
| `Turret` | `shoot` |
| `Block` | `size`, `health` |
| `UnlockableContent` | `description`, `techNode` |

Following the same inheritance chain listed earlier, we can conclude that an `ItemTurret` is just a specialized form—a subclass—of `Turret`, and so on for `Block` and `UnlockableContent`. An `ItemTurret` has
- an `ammoTypes` field because it itself defines that field;
- a `shoot` field because it **inherits** them from `Turret`;
- `size` and `health` fields because it **inherits** them from `Block`; as well as
- `description` and `techNode` fields because it **inherits** them from `UnlockableContent`.

However, the reverse isn't true:
- an `UnlockableContent` _isn't_ necessarily a `Block` (it might be an `Item`, or a `Liquid`, etc.);
- a `Block` _isn't_ necessarily an `Turret` (it might be some other completely different block like power generators or walls); and
- a `Turret` _isn't_ necessarily an `ItemTurret` (it might be a power turret, a liquid turret, etc.).

---

Up until this point, this specific usage of inheritance is, in fact, _exactly_ how every block types and block entities are defined in Mindustry. With this knowledge, you can definitely just go ahead and make any kind of block types and entities (referred to as `Building`s) to your liking.

> And the same goes for **units** and **bullets**, yes?

**No**, unfortunately not. **Even less so** for bullets. Remember, this section is titled **The "Component,"** yet we haven't talked about this at all. This gets us to the last step; the actual general approach that Mindustry uses, which is

### Composition by Inheritance

Inheritance is already covered, i.e., an "*is a*" relation. Think of composition as a "*has a*" relation. Mindustry actually uses composition everywhere. The pattern isn't really obvious in **block** entities, but it is in **unit** entities. More specifically, every unit entity (and by extension, all entities) actually store their states and behave according to their "components" list.
| Unit type | Unit entity components |
|-----------|------------------------|
| <img height="24" align="top" alt="flare" src="https://github.com/user-attachments/assets/184f4795-31ed-4180-8e57-63e3bb0dbf4a" /> <img height="24" align="top" alt="horizon" src="https://github.com/user-attachments/assets/ca970f4a-5f6e-4307-af00-f6ee016f4680" /> <img height="24" align="top" alt="zenith" src="https://github.com/user-attachments/assets/e99dfb49-cfee-4501-88d8-d6b32d635e3a" /> <img height="24" align="top" alt="antumbra" src="https://github.com/user-attachments/assets/0de11f86-676b-4c9c-a062-5b146cb054e4" /> <img height="24" align="top" alt="eclipse" src="https://github.com/user-attachments/assets/9485724f-dcf5-4213-a761-4e418e7fc09e" /> | Has **unit** component |
| <img height="24" align="top" alt="dagger" src="https://github.com/user-attachments/assets/ffa36dac-4094-469d-9e8e-3ff7b7c8e30d" /> <img height="24" align="top" alt="mace" src="https://github.com/user-attachments/assets/0128825a-a484-487b-aa15-fe13e09c0815" /> <img height="24" align="top" alt="fortress" src="https://github.com/user-attachments/assets/b32f2d83-6a74-4a82-8d5e-fdb6e850ddba" /> <img height="24" align="top" alt="scepter" src="https://github.com/user-attachments/assets/d5d961eb-b5b7-4b00-8e7f-b92c0d29bc16" /> <img height="24" align="top" alt="reign" src="https://github.com/user-attachments/assets/3baf84b5-8d8e-4c85-809d-fe83af99207a" /> | Has **unit** + **mech** components |
| <img height="24" align="top" alt="merui" src="https://github.com/user-attachments/assets/5de609a4-a8d1-45c2-80ef-e736d4dc4efb" /> <img height="24" align="top" alt="cleroi" src="https://github.com/user-attachments/assets/86ba4f46-0e1b-4348-9b02-040d1abfa6fd" /> <img height="24" align="top" alt="anthicus" src="https://github.com/user-attachments/assets/0d16020b-f50b-48e4-a8e9-215178a30831" /> | Has **unit** + **naval** compoents |

As previously stated, entities are **stateful constructs**, and these states and behaviors are defined by the list of "components" they have. Notice that all entities listed in the table above have **unit** components; this is simply because unit entities are just entities that have the **unit** component. Similarly, block entities are just entities that have the **building** component, and bullet entities are just entities that have the **bullet** component.

Mindustry does some mixes and matches with a fairly large amount of component definitions, combining many of them to **generate** entity `class`es to the game's liking. This brings us back to the preamble:
> ```java
> //mech
> ... @EntityDef({Unitc.class, Mechc.class}) ...
>
> //legs
> ... @EntityDef({Unitc.class, Legsc.class}) ...
> ```

What `@EntityDef` does is generate these entity classes
```java
//MechUnit.java, generated from @EntityDef({Unitc.class, Mechc.class})
public class MechUnit extends Unit implements Unitc, Mechc, ... { /* ... */ }

//LegsUnit.java, generated from @EntityDef({Unitc.class, Legsc.class})
public class LegsUnit extends Unit implements Unitc, Legsc, ... { /* ... */ }
```
and assign them automatically to the specific `UnitType` fields that requested to generate the entity classes in the first place—specifically, it sets their `constructor` field to `MechUnit::create` and `LegsUnit::create` respectively.

> [!NOTE]
> "**Generate**" here refers to source files generation. Yes, the `MechUnit` and `LegsUnit` (and others) classes are generated via compile-time. You won't find the source for these classes anywhere in Mindustry's GitHub—you _will_, however, be able to find `UnitComp`, `MechComp`, and `LegsComp`. This will be explained in detail in the next section about using EntityAnno.

This is also where inheritance comes into play. Notice that
- `MechUnit` has
  - the **unit** component, because it **implements** `Unitc`;
  - the **mech** component, because it **implements** `Mechc`; and
- `LegsUnit` has
  - the **unit** component, because it **implements** `Unitc`;
  - the **legs** component, because it **implements** `Legsc`.

Effectively, this means Mindustry uses a composition model for the entities that is powered with inheritance. Yes, those are also fairly big words, but you don't really need to worry about this.

> [!TIP]
> The phrase "**implements** _[`interface`]_" is basically the same with "**inherits** _[`class`]_" for our purposes. The only difference is "**inherit**" is used for `class`es, while "**implement**" is used for `interface`s.
> 
> It is beneficial to understand how Java `interface`s work.

---

Now that we know how entity composition classes work, surely you can go straight to defining your own custom `Unit` classes...

...**not**! At least, not without EntityAnno! The issue is the `@EntityDef` annotation (among others) is not present at all outside of Vanilla's source code. You can't simply drop it in as a dependency either, because everything is hard-coded. Fortunately for you, EntityAnno exists to bridge this gap—it brings **all** of entity-related annotations from Vanilla into your mod, _and more!_ This Wiki will walk you through all about using EntityAnno in the [next page](./Using-EntityAnno).