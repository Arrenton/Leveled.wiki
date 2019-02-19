## What Are Abilities

Abilities are the things you unlock after leveling up a [**Primary Attributes**](https://github.com/Arrenton/Leveled/wiki/Attributes#primary-attribute-definitions). You can make your own `Abilities` by extending the `Ability` class. The class contains a bunch of methods which you can override. These methods are called when their appropriate `ModPlayer` methods are called.

An example would be Fortitude's Defender 01:
```csharp
sealed class FortitudeDefender01 : FortitudeAbility
{
    public FortitudeDefender01() : base(10, 1, 3, 3, false, "fortitude-defender-1")
    {
    }

    public override void PreUpdateMovement(LeveledPlayer player)
    {
        if (player.player.statLife <= player.player.statLifeMax2 * 0.2)
            player.Resistance.Mod += player.Level >= 3 ? player.Level / 3 : 1;
    }
}
```

The code for `FortitudeAbility` is:
```csharp
abstract class FortitudeAbility : Ability
{
    protected FortitudeAbility(int requiredAttributeLevel, int requiredCombinedLevel, int requiredAP, 
                               int iconID, bool passive, string unlocalizedName) :
         base(PrimaryAttributeDefinitionManager.Fortitude, requiredAttributeLevel, requiredCombinedLevel, 
              requiredAP, iconID, passive, unlocalizedName)
    {
    }
}
```

You then need to register the ability with the [AbilityManager](https://github.com/Arrenton/Leveled/wiki/Managers):
```csharp
AbilityManager.Register(new FortitudeDefender01());
```

This code needs (as far as our testing goes) in `PostSetupContent` of your `Mod` implementing class.