# Processing and automation

| Machine | What it processes |
| --- | --- |
| Electric arc furnace | Four parallel lanes using ordinary smelting recipes. |
| Electric rock crusher | Three parallel lanes using MMDLib crushing recipes. |
| Electric oven | Smelting recipes that produce food. |
| Electric distiller | Power Advantage distilling recipes; 1,000 mB input and output tanks. |
| Petro-plastic refinery | Accepted tagged oils to plastic; 100 mB per ingot with default settings. Check the refinery's accepted fluids rather than assuming all crude oils qualify. |
| Electric pump | Extends a shaft, traces flowing fluid to sources and pushes to adjacent fluid handlers. It needs room for a full 1,000 mB bucket to pump. |

Processing needs a valid input, FE and room for the complete output. Inspect the input and output tanks separately. The pump can leave sufficiently large bodies of tagged water or lava intact; small or untagged bodies can drain away. Redstone stops the pump.

## Automated assembler

Set a **3-by-3 ghost pattern**, load real ingredients into the parts buffer and leave room in the output. The assembler imports ordinary shaped and shapeless crafting recipes that fit its grid. Special crafting serializers and recipe IDs ending in `_manual_only` are not imported. Pack authors can define explicit assembler recipes that override imports. A recipe visible in a crafting table is therefore not always available in the assembler.

[Processing reference](https://github.com/MinecraftModDevelopmentMods/ElectricAdvantage3/blob/3.0.1.121012%2BNeo/docs/processing.md) | [Pump reference](https://github.com/MinecraftModDevelopmentMods/ElectricAdvantage3/blob/3.0.1.121012%2BNeo/docs/pump.md) | [Assembler recipe format](https://github.com/MinecraftModDevelopmentMods/ElectricAdvantage3/blob/3.0.1.121012%2BNeo/docs/assembler.md)
