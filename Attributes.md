## What are attributes

Attributes are separated into two categories : the [**Primary Attributes**](https://github.com/Arrenton/Leveled/wiki/Attributes#primaryattributedefinitions) and the [**Secondary Attributes**](https://github.com/Arrenton/Leveled/wiki/Attributes#secondaryattributedefinitions).

These classes are **immutable** since they serve as a definition and have their corresponding `Player` classes.

## Primary Attribute Definitions

Primary attribute definitions (the class `PrimaryAttributeDefinition`) are things that display in the [Power Flower](https://github.com/Arrenton/Leveled/wiki/PowerFlower) automatically, f.e. Physique and Attunement. They have the following properties:
* `Name` : inherited from `ICanBeRegistered`, this is the text displayed on the [Power Flower](https://github.com/Arrenton/Leveled/wiki/PowerFlower), f.e. Physique and Attunement.
* `MaxLevel` : the maximum level attainable for a specific Primary Attribute, f.e. 30 for the default Leveled Primary Attribute.
* `Color` : the color for the [Petal](https://github.com/Arrenton/Leveled/wiki/PowerFlower#Petal) in the [Power Flower](https://github.com/Arrenton/Leveled/wiki/PowerFlower).
* `CanBeRemoved` : defines wether or not the element can be removed from its corresponding [Registry](https://github.com/Arrenton/Leveled/wiki/Registries); see [Clearing a Registry](https://github.com/Arrenton/Leveled/wiki/Registries#clearing-a-registry) for more information on its usage.

For an example on its usage, check [here](https://github.com/Arrenton/Leveled/wiki/Examples#defining-and-registering-a-primary-attribute)!

## PlayerPrimaryAttribute

Player primary attributes (the class `PlayerPrimaryAttribute`) are the things that contain the current level, points, etc. for the corresponding [Power Flower](https://github.com/Arrenton/Leveled/wiki/Attributes#primaryattributedefinitions). These are the things you'll want to access when dealing with scaling or requirements most of the time. They have the following properties:
* `PrimaryAttributeDefinition` : the `PlayerPrimaryAttribute` uses this as a way to reference what its for.
* `Level` : the level the player is in the corresponding attribute.
* `Points` : the **total** amount of points has the player invested in the corresponding attribute.
* `RequiredPoints` : the amount of points required for the next level. This is mostly used in the user interface.