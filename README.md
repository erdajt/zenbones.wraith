# zenbones

zenbones for [wraith](https://github.com/erdajt/wraith).

| theme | |
| --- | --- |
| `zenbones` | dark |
| `zenbones-light` | light |
| `forestbones` | dark |
| `forestbones-light` | light |
| `neobones` | dark |
| `neobones-light` | light |
| `tokyobones` | dark |
| `tokyobones-light` | light |
| `rosebones` | dark |
| `rosebones-light` | light |
| `seoulbones` | dark |
| `seoulbones-light` | light |
| `duckbones` | dark |
| `kanagawabones` | dark |

## use it

wraith brings it with [themes.wraith](https://github.com/erdajt/themes.wraith), so `/theme` lists it without this package. for a copy of your own declare it in `init.lua` and choose it in `config.yaml`:

```lua
require("shroud").setup({
	{ "erdajt/zenbones.wraith", config = true, priority = 1000 },
})
```

```yaml
theme: zenbones
```

## colors

the values are those of https://github.com/zenbones-theme/zenbones.nvim, unchanged. MIT, copyright (c) 2022 michael chris lopez.

## development

format lua with [stylua](https://github.com/JohnnyMorganz/StyLua) 2.6.0 using the repository's [configuration](stylua.toml).

licensed under [gnu gpl v3](LICENSE).
