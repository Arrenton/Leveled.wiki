## Defining And Registering A Primary Attribute

Creating a [Primary Attribute Definition](https://github.com/Arrenton/Leveled/wiki/Attributes#primary-attribute-definitions) is actually quite simple: you simply need to create a definition and register it!

```c#
public void Load()  
{
    PrimaryAttributeDefinitionsRegistry.Instance.Register(CustomAttribute = 
              new PrimaryAttributeDefinition("CustomAttribute", 30, new Color(128, 128, 128)));
}

public PrimaryAttributeDefinition CustomAttribute { get; private set; }
```
It's very important to keep a reference to this attribute somewhere, unless you want to write
```c#
Main.player[Main.myPlayer].GetModPlayer<LeveledPlayer>().GetPlayerPrimaryAttribute(PrimaryAttributeDefinitionsRegistry.Instance.Get("CustomAttribute"));
```

instead of just
```c#
CustomAttribute.GetPlayerPrimaryAttribute(Main.player[Main.myPlayer]);
// or
leveledPlayer.GetPlayerPrimaryAttribute(CustomAttribute);
```
