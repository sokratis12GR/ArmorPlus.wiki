Welcome to the ArmorPlus developing integrations wiki!
===

### Getting Started
===

Firstly you will need to download ArmorPlus' latest version from [CurseForge](https://minecraft.curseforge.com/projects/armorplus) or from [here](http://fdn.redstone.tech/TheDragonTeam/armorplus/jars/) you can download dev versions.

Then you will need to place armorplus inside `/libs/` and you will need to run `gradlew setupDecompileWorkspace`

### Integrations
===

You can add recipes to the 3 benches in armorplus

* Tier 1 - Workbench (3x3)
* Tier 2 - High-Tech Bench (4x4)
* Tier 3 - Ulti-Tech Bench (5x5)

You can register recipes using `WorkbenchRegistry` for the workbench, `HighTechBenchRegistry` for the high-tech bench or `UltiTechBenchRegistry` for the ulti-tech bench

#### Examples

```JAVA
        WorkbenchRegistry.addRecipe(new ItemStack(Blocks.COAL_BLOCK), "CCC", "CCC", "CCC", 'C', Items.COAL);
```