**_This page assumes you're new to the bot. If you aren't, might be worth a read anyways._**
***
So, you wanna use the bot, but you're confused on something? Anything not adding up?\
There are a few basics you'll want to go over:
### Tile Positioning
> Tiles appear in the render based on where you put them in the text.\
> Space separates tiles horizontally, and new lines separate vertically.\
> An empty tile can be put with `-`.
> > `baba keke me`\
> > `fofo - jiji`\
> > `it badbad monster`\
> > ![render_2022-07-20_00 35 53](https://user-images.githubusercontent.com/59123926/179870997-ae20939b-5e3f-4bb2-b0c5-14bd1c3ab1cd.gif)
### Tile Stacking
> Want more than one tile in one place? The bot can do that!\
> The z-index of a tile is determined by splitting with `&` signs.
> > `-&cursor cursor:red`\
> > ![render_2022-07-20_00 40 02](https://user-images.githubusercontent.com/59123926/179871328-3dc0417f-aa90-4fd8-bd92-f1f67a372aa3.gif)\
> > <sup>Note that the left cursor was drawn above the right one.</sup>
### Variant Basics
> _**If you want to know more about variants, [visit the Variants page.](Variants)**_\
> Variants are a way of altering the appearance or influence of a tile.\
> Variants are applied by appending them to a tile's name with a colon, like `tile:variant_one:variant_two`.\
> All variants[*](## "This doesn't apply to :prop because it's coded really jankily. I need to get around to redoing that...") apply in the order you put them in.\
> For example, in `tile:v1:v3:v2`, `v1` would apply first, then `v3`, and finally `v2`.
### Text
> Text can be accessed by prefixing a tile with or `rule_`, `text_`.\
> There's also `=rule`, which has this on by default. You can get tiles here with `tile_`.\
> If you don't feel like remembering, the `$` character gets replaced by either `text_` or `tile_`, depending on the command.
> 
> The bot can also generate text sprites! \
> If you type a text tile that doesn't exist, the bot will generate it.
> * The following characters are available:\
>   `.?!'()-_0123456789abcdefghijklmnopqrstuvwxyzúбгджийлпуфцчшщъыьэюяё`
> * To split the text manually, use `/` at the desired split point.
> * If you want an empty space, use `~`.
> > `create - cr/eate - cre~/~ate`\
> > ![render_2022-07-20_01 07 17](https://user-images.githubusercontent.com/59123926/179873755-5f4a9dfe-80c1-4752-80ee-fea2f4edb9a4.gif)
>
> If you want this text to look like a property, use the `:prop` variant.\
> If there's in-game text you want to look like a noun, use the `:noun` variant.
> <details><summary>(SPOILERS) Note</summary>
> 
> > Text can also be generated as seen in ABC-2, with 2-letter text.\
> > This is done with the `:letter` variant.\
> > Note that a different list of characters are available: `!()0123456789_a*bcdefghijklmnop.q?rstuvwxyzúбгджийлпуфцчшщъыьэюяё`
> </details>