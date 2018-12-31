## What They Are & How To Use Them

**NOTE: Most registries have a bunch of "obsolete" fields. Feel free to use them, as they're marked as obsolete for our own sake. Keep in mind that you should always check wether or not the fields you're using are null.**

Leveled works with a system of **Registries**:
* The registries are all children of the `GenericRegistry<TRegistryOf, TRegistryType>`, where `TRegistryOf` is the type the registry contains (such as `Ability`, `PrimaryAttributeDefinition`, etc.) and `TRegistryType` is the class itself.
* The registries can all be accessed using `Registry.Instance` (`Registry` being the registry's class, such as `AbilitiesRegistry` or `PrimaryAttributeDefinitionsRegistry`). `Instance` is a singleton property of type `TRegistryType`.  
* Any `GenericRegistry` has duplication verification by using the `Name` property of the `TRegistryOf` instance.
* The `Initialized` property is set to true once Leveled finishes initializing the `Registry` with its default content.


The methods all the registries have are as follow:
* `Get(int index)` : returns the instance of `T` found at the corresponding index.
* `Get(string name)` : returns the instance of `T` found with the given name; null if there is no entry.
* `GetIndex(TRegistryOf item)` : returns the index for the specified instance of `TRegistryOf`; -1 if not found.
* `GetIndex(string name)` : returns the index for the specified instance of `TRegistryOf`; -1 if not found. 
* `RequestClear()` : schedules the registry's content for deletion; see [Clearing a Registry](https://github.com/Arrenton/Leveled/wiki/Registries#clearing-a-registry) for more information.
* `Register(TRegistryOf item)` : adds the item to the registry **_if it does not already contain an entry with the same name_** and returns true if the item was succesfully added; false if the registry already contains an entry with the same name. This method is thread-safe. 
* `Remove(TRegistryOf item)` : tries to remove an item from the registry and returns true if it succeeded; otherwise false. This method is thread-safe.

## Clearing A Registry
If your mod ever requires a clean registry to work with, all you need to do is `Registry.Instance.RequestClear()` (replacing `Registry` by the registry you want to clear, such as `AbilitiesRegistry`). One such use for this method would be removing all the default `PrimaryAttributeDefinition` and replacing them by your own, using Leveled as a base for a completely different experience. 

There are a few rules to such a method however: 
* If the registry's `AllowsRemoval` property is set to false, the contents will never be cleared, regardless of what method is used. Only Leveled itself can directly clear a registry.
* A registry might have `AllowsRemoval` set to true, but if an item has its own `CanBeRemoved` property set to false, the item will not be removed. An example of this would be the `LifePoints` attribute in `SecondaryAttributeDefinitionsRegistry`.
* When `RequestClear()` is called, it marks the registry's content for deletion. If there are more than two marks, **_the registry will not clear_**!

If a registry is cleared, the property `ClearedAtRuntime` will be set to true; otherwise, it will stay as false. It is thus recommended to verify this variable during the `PostSetupContent()` method of your `Mod` class.

## Leveled Registries
* `AbilitiesRegistry` (extends the `GenericRegistry<Ability, AbilitiesRegistry>`) : contains all the registered player [Abilities](https://github.com/Arrenton/Leveled/wiki/Abilities).
* `LeveledCallablesRegistry` (extends the `GenericRegistry<LeveledCallable, LeveledCallablesRegistry>`) : contains all the methods usable by the [Call](https://github.com/blushiemagic/tModLoader/wiki/Expert-Cross-Mod-Content#call-aka-modcall-intermediate) method from tModLoader.
* `PrimaryAttributeDefinitionsRegistry` (extends the `GenericRegistry<PrimaryAttributeDefinitions, PrimaryAttributeDefinitionsRegistry>`) : contains all the registered [PrimaryAttributeDefinition](https://github.com/Arrenton/Leveled/wiki/Attributes#primary-attribute-definitions). 
* `SecondaryAttributeDefinitionsRegistry` (extends the `GenericRegistry<SecondaryAttributeDefinition, SecondaryAttributeDefinitionsRegistry>`) : contains all the [SecondaryAttributeDefinition](https://github.com/Arrenton/Leveled/wiki/Attributes#secondary-attribute-definitions). 