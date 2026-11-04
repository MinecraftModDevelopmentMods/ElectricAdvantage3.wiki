# Materials and recipe troubleshooting

Lithium and sulfur use MMDLib material definitions, with deposits supplied to MMD OreSpawn. Check the active world profile and newly generated chunks before looking for a missing deposit. Lithium can be smelted from ore or dust, and its ingots and nuggets convert both ways. The crusher uses MMDLib's data-driven crushing recipes.

## A recipe is missing

1. Check whether its required material tags are populated. Several recipes depend on items from other mods, including particular metal plates, electronics ingredients, or rubber/plastic. A look-alike item outside the tag won't count.
2. Check the actual recipe JSON for alternatives and conditions. For example, the cable has rubber and plastic variants. Power Advantage Revived's optional Bioplastic as Rubber data pack can add compatibility to rubber tags for that world.
3. Reload server data after pack changes. Electric Advantage 3 does not provide the old shared progression-mode switch; pack makers can override recipes directly.
4. For a missing assembler pattern, check whether the recipe uses an importable serializer or needs an explicit assembler recipe.

Complete survival progression with external material providers is still a verification boundary. Check the intended pack's material set rather than assuming the required libraries provide all ingredients.

[Materials and IDs](https://github.com/MinecraftModDevelopmentMods/ElectricAdvantage3/blob/3.0.1.121012%2BNeo/docs/materials.md) | [Recipe files](https://github.com/MinecraftModDevelopmentMods/ElectricAdvantage3/tree/3.0.1.121012%2BNeo/src/main/resources/data/electricadvantage/recipe)
