## Making Town NPCs Level Up With Downed Bosses ##

You can make **ALL** NPCs scale with different conditions by adding a `LevelAffectingDelegate` to the `LeveledNPCStats` class with the `AddTownNPCLevelAffection`: 
```csharp
AddTownNPCLevelAffection((ref int level) => LeveledNPCStats.StandardLevelAffection(NPC.downedBoss1, ref level, 5));
```

If you want to add a condition that only affects a specific NPC, you can use the `AddTownNPCLevelAffection` method:
```csharp
AddTownNPCLevelAffection(NPCID.Angler, (ref int level) => LeveledNPCStats.StandardLevelAffection(NPC.downedBoss1, ref level, 5));
```

To add a condition to multiple different NPCs, you can use the `AddTownNPCLevelAffection` method:
```csharp
AddTownNPCLevelAffection((ref int level) => LeveledNPCStats.StandardLevelAffection(NPC.downedBoss1, ref level, 5), NPCID.Angler, NPCID.Merchant);
```