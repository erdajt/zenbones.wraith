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

the configuration wraith starts with has this line. add it to the list in your own `require("shroud").setup`, or run `/shroud add erdajt/zenbones.wraith`:

```lua
{ "erdajt/zenbones.wraith" }
```

`/theme zenbones` uses it. every theme is one file in `colors`, and a start reads only the one in use.

## colors

the values are those of https://github.com/zenbones-theme/zenbones.nvim, unchanged. MIT, copyright (c) 2022 michael chris lopez.

## development

format lua with [stylua](https://github.com/JohnnyMorganz/StyLua) 2.6.0 using the repository's [configuration](stylua.toml).

licensed under [gnu gpl v3](LICENSE).
