DocMod 7.0 and higher allow you to easly create your own sonic screwdriver!

# Step 1 - Item Class
Create a class, that you will extends to ```SonicItem``` from ```be.ninedocteur.docmod.common.item.sonic.SonicItem```
Chose the constructor:
If want to have a off version of your sonic, use the constructor with Properties and ItemLike; (Watch step 4 to see how to change the version)
If you have a single version of it, use the constructor with a Properties;

# Step 2 - Setup sound, and interaction
In your constructor, add and choose what you want:
```java
this.setupSonic(SoundEvent yourSonicSound, boolean canShears, boolean canInteractWithBlock, boolean canSmeltOre, boolean canOpenCloseDoor, boolean canIngnitTnt, boolean canInteractWithRedstone, boolean canRepairAnvil);
```
You can see more information down for the interactions

If you want the default sound of the sonic you can use
```java
getDefaultSonicSound();
```

# Step 3 (Optional) - Add a credits
If you want add a tooltips for instance who have created it, you can use :
```java
this.addCredits(Component component);
```

# Step 4 (Optional) - Use 2 versions of your sonic
If you have a off version of it, use the constructor with Properties and ItemLike
Then your super must be like that:
```java
super(properties, itemToReplaceWith);
```

Note that i've had the possibility to replace it with a block

***
Interactions

| Shears                      | Block       | Ore Smelting            | Door Interaction | TNT Ignit | Redstone Interaction   | Anvil Interaction |
|-----------------------------|-------------|-------------------------|------------------|-----------|------------------------|-------------------|
| Sheep                       | Break glass | Iron                    | All doors        | Ignit TNT | Redstone Lamp (on/off) | Repair Anvils     |
| Everything related to shear |             | (WIP, More coming soon) |                  |           |                        |                   |
|                             |             |                         |                  |           |                        |                   |

***
