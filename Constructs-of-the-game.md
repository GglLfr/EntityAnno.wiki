> [!IMPORTANT]
> This page assumes you possess some minimal degree of knowledge of Java modding. If you don't, refer to these previous articles **`(TODO)`**:
> - **`(TODO)`**

# Preamble
Take a look at Mindustry's [`UnitTypes`](https://github.com/Anuken/Mindustry/blob/067c720a8817c1c9fb586c03898a7d948caaed56/core/src/mindustry/content/UnitTypes.java#L31-L95), which is where all unit types are defined. You will find something quite interesting:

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
- how Mindustry's unit entity classes work; and
- the general idea of how you can apply this for your mod.

# The "Entity"
> [!TIP]
> This section is not exclusive to Java—in fact, there is an entire paradigm often used in game development called [Entity Component System](https://en.wikipedia.org/wiki/Entity_component_system), or ECS for short.
> 
> Mindustry does not *actually* do "true" ECS, but it uses a design that is loosely based on it. Hence, many concepts from ECS will be brought over here. If you're an aspiring game developer, give ECS a good read!

> [!NOTE]
> Skip this section if you're already knowledgeable about "entity" vs "type" (e.g., `Building` vs `Block`, `Unit` vs `UnitType`).

First and foremost, we need to clarify what an "entity" even is.

Consider <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" />. You place one near your core, another behind your walls, and maybe another one in the launch zone waiting for imminent instant destruction. Notice that each <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" /> has its own "mind;" they can rotate independently with each other, shoot at their own targets, have their own individual health and ammo, and so on.

That is to say, each <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" /> that you placed is its own "entity," i.e. a **stateful construct** that live in the game instance. When you place a <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" />, a new `Building` entity is created to hold the state of the block that you just placed. When you break the <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" />, or when it gets destroyed by enemies, the entity of that block is erased from the game instance. This ensures that all <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" /> blocks are unique and different from each other...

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
> This section marks where things start getting more technical. Even though "component" is an integral part of ECS, Mindustry diverges from traditional ECS approach significantly. This article deliberately steers in the direction of how things are done in Mindustry.

Now that we know what entities are, let's inspect them more.

Imagine a simple map, with your <img height="24" align="top" alt="core" src="https://github.com/user-attachments/assets/bca69d75-0bb2-4c20-a44b-e1c90ec857a3" /> protected by some <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" />s and <img height="24" align="top" alt="image" src="https://github.com/user-attachments/assets/2b98ed20-2d90-419a-b2d3-191f4f87bdb6" />s defending against some <img height="24" align="top" alt="dagger" src="https://github.com/user-attachments/assets/09dd364e-4971-40e4-8a32-6ab08d9efa68" />s and <img height="24" align="top" alt="flare" src="https://github.com/user-attachments/assets/060aa0b8-58c8-4e53-8c85-6ffdfa432cab" />s in the distance. By the time the enemy approaches, your turrets and the enemy units shoot bullets at each other. All the **buildings**, **units**, and **bullets** you're witnessing are entities. They have their own individual states and behaviors. However, while they are *different* individual entities, upon closer inspection we can notice that some entities are quite *similar* in behavior with each other; particularly,
- <img height="24" align="top" alt="core" src="https://github.com/user-attachments/assets/bca69d75-0bb2-4c20-a44b-e1c90ec857a3" />, <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" />, and <img height="24" align="top" alt="image" src="https://github.com/user-attachments/assets/2b98ed20-2d90-419a-b2d3-191f4f87bdb6" /> are stationary building entities;
  - <img height="24" align="top" alt="duo" src="https://github.com/user-attachments/assets/c05041fb-ba32-4896-943d-772f74b516b8" /> and <img height="24" align="top" alt="image" src="https://github.com/user-attachments/assets/2b98ed20-2d90-419a-b2d3-191f4f87bdb6" /> can shoot bullets and be controlled by the player;
- <img height="24" align="top" alt="dagger" src="https://github.com/user-attachments/assets/09dd364e-4971-40e4-8a32-6ab08d9efa68" /> and <img height="24" align="top" alt="flare" src="https://github.com/user-attachments/assets/060aa0b8-58c8-4e53-8c85-6ffdfa432cab" /> are mobile combat entities (albeit they maneuver differently; one walks while the other flies); and
- the bullets are ephemeral entities that damage other entities in opposing teams.