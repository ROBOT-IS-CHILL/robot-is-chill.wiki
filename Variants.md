# This page is still under construction!
***
# Table of Contents
TODO: fill this in
***
<details><summary>

### Raw Variants
</summary>

> A raw variant (e.g. direction) can be applied using `:<var>`, with `var` being a number corresponding to a variant.\
> This is hard to work with, so some shorthands are made.
> * Direction can be specified with `:right/:r`, `:up/:u`, `:left/:l`, or `:down/:d`
> * Animation frames can be specified with `:a[0-3]` (e.g. `a0`,`a1`)
> * Sleep can be specified with `:s/:sleep`
> * Tiling can be specified with `:tr/:tu/:tl/:td`
>
> It's important to note that these can be combined to reach different variants.\
> Some examples:
> > `baba:l:a1`
> >
> > ![render_2022-07-12_23 16 15](https://user-images.githubusercontent.com/59123926/178614192-4aa8bb1f-cd94-466d-ba89-3123aed8bd10.gif)
> 
> > `belt`\
> > `belt:a1`
> > 
> > ![render_2022-07-12_23 18 29](https://user-images.githubusercontent.com/59123926/178614391-17afdd27-58c7-4839-88ff-8bc527919ed7.gif)
> 
> > `line:tu:tl line:tu:tr`\
> > `line:td:tl line:td:tr`
> > 
> > ![render_2022-07-12_23 21 53](https://user-images.githubusercontent.com/59123926/178614797-9f12a453-05b4-4a9d-b4db-faaa6a47f8c1.gif)

</details>

<details><summary>

### Text Appearance
</summary>

> There are a few variants to make text look different. (todo: reword this)
> > `:prop` makes the text or tile appear as a property.
> > 
> > `wall&baba:mask wall&baba:cut`
> > 
> > ![render_2022-07-13_23 31 47](https://user-images.githubusercontent.com/59123926/178854248-fb28aad5-8572-418a-a8b5-b03ce6f7d0c9.gif)
> 
> > `:noun` makes the text appear as a noun.
> > 
> > `text_you:noun`
> > 
> > ![render_2022-07-13_23 33 54](https://user-images.githubusercontent.com/59123926/178854430-d2276e87-66ad-48db-9249-5fef3db9d764.gif)
> 
> > `:letter` makes the text appear as a 2-long letter. This only works for 1 or 2-long text.
> > 
> > `text_me:letter`
> > 
> > ![me](https://user-images.githubusercontent.com/59123926/178866614-aa566cf2-d5d3-4c08-882e-22eace35977a.gif)

</details>

<details><summary>

### Colors
</summary>

> A tile can be colored in many ways.
> 1. **Palette Index**\
>    A tile can use the render's palette to change its color.
>    _<sup>[[see also]](./Flags)</sup>_\
>    The syntax for this is `:<x>/<y>`, with x and y corresponding to a 2d coordinate on the palette image.\
>    The palette defaults to this:
>    > ![palette_default](https://user-images.githubusercontent.com/59123926/178615091-697d664f-dbe2-4e5d-a791-5dbf3bcadd67.png)
> 2. **By Name**\
>    Since remembering all of the color indexes is pretty hard, there are shorthands for popular colors.\
>    You can use these in place of a palette index (e.g. `baba:red`).\
>    These shorthands are listed in the table below:
>    
>    <details><summary>
>    Shorthands
>    
>    </summary>
>
>    |Color Name|Palette Index|
>    |----------|-------------|
>    |`maroon`|`2/1`|
>    |`gold`|`6/2`|
>    |`red`|`2/2`|
>    |`orange`|`2/3`|
>    |`yellow`|`2/4`|
>    |`lime`|`5/3`|
>    |`green`|`5/2`|
>    |`cyan`|`1/4`|
>    |`blue`|`1/3`|
>    |`purple`|`3/1`|
>    |`pink`|`4/1`|
>    |`rosy`|`4/2`|
>    |`grey`|`0/1`|
>    |`gray`|`0/1`|
>    |`black`|`0/4`|
>    |`silver`|`0/2`|
>    |`white`|`0/3`|
>    |`brown`|`6/1`|
>    </details>
>
> 3. **By RGB**\
>      _If you don't know what RGB is, watch [this video.](https://www.youtube.com/watch?v=lL0pxSslCzo)_\
>    Of course, if you want more than just what's in the palettes, you can use RGB.\
>    This is done using `:#<RGB>`, where `RGB` is a hexadecimal RGB color.\
>    For example:
>    > `baba:#daffaf`\
>    > ![render_2022-07-12_23 42 52](https://user-images.githubusercontent.com/59123926/178616619-80734e27-39d1-429d-935e-b2ebd6dd8eff.gif)
> 4. **Randomly**\
>    This is admittedly mostly useless, but you can make the color of a tile change randomly per render.
>    You can choose between having a random RGB color, or having a random palette index.
>    The former is done with `:random`, while the latter is done with `:randpal`.
> 5. **By Name, but RGB**\
>    There's a plethora of custom color names for RGB, and you can use them as like in example 2.
>    The custom colors are as follows:
>    <details><summary>
>    RGB Shorthands
>    
>    </summary>
>
>    |Color Name|RGB Hex|
>    |----------|-------|
>    |`mint`|`#00ee8a`|
>    |`blueberry`|`#8f94c5`|
>    |`night`|`#131457`|
>    |`haten`|`#433bff`|
>    |`apple`|`#b13e53`|
>    |`lemon`|`#ffcd75`|
>    |`grape`|`#5d275d`|
>    |`magenta`|`#ff00ff`|
>    |`cherry`|`#ff4750`|
>    |`rose`|`#ff84b9`|
>    |`azure`|`#007fff`|
>    |`mud`|`#5c4742`|
>    |`dreamvoyager`|`#df4fe1`|
>    |`cobalt`|`#206694`|
>    |`digin`|`#4cff00`|
>    |`adr`|`#fcec94`|
>    |`fullest`|`#00c000`|
>    |`mrld`|`#82ff97`|
>    |`ping`|`#ed4245`|
>    |`ocean`|`#b0e0d6`|
>    |`violet`|`#4422ff`|
>    |`blurple-old`|`#7289da`|
>    |`blurple`|`#5865f2`|
>    </details>
>
> **Note**\
> Another shorthand is that `:in` will make a tile appear "inactive", as if it was text in-game that wasn't part of a rule.
</details>

<details><summary>

### Transforms
</summary>

> Tiles can be moved around, rotated, scaled, squished, whatever!\
> All this can be done easily with these variants:
> > **Scale**\
> > Tiles can be scaled with `:scale[<xy>|<x>/<y>]`.\
> > This means that `:scale2` will grow to 2 times its original size,\
> > `:scale1/0.5` will squish to half size on the x axis only,\
> > and `:scale(1/3)` will shrink to one third of its original size.
>
> > **Flip**\
> > You can flip a tile vertically or horizontally with `:flipx` or `flipy` respectively.
>
> > **Rotate**\
> > Tiles can be rotated with `:rotate<degrees>`,\
> > with `degrees` being the clockwise rotation of the tile.\
> > Note that rotation can and will change the bounding box of a sprite.\
> > <sub>_**Note:** A bounding box is the area that the tile's sprite takes up, including empty space. Most tiles' bounding boxes start out as 24x24._</sub>
>
> > **Displace**\
> > You can displace a tile with `:displace<x>/<y>`.\
> > This displaces it `x` pixels right, and `y` pixels downwards.\
> > There's also a few for convenience, being `land` and `norm`.\
> > `land` moves the tile to the bottom of its sprite bounds, moving it directly above the top of the below tile.\
> > `norm` normalizes the tile's position, centering it.
> 
> > **Free Warp**\
> > Honestly, this one is kinda confusing.\
> > This takes each corner of a tile, and moves it independently of the others.\
> > This is done with `warp(<x1/y1>)(<x2/y2>)(<x3/y3>)(<x4/y4>)`, where `x1`-`x4` and `y1`-`y4` correspond to the displacement of the top left, top right, bottom right, and bottom left corners respectively.\
> > This can't create a concave shape, as the math behind it can't handle that.

</details>

<details><summary>

### Blending and Masking
</summary>

> _This section assumes you know what RGB colors are. If you don't, there's a link in the Colors section to a video to watch._\
> Blending modes alter the way the tile's colors overlay on top of the tiles below it.\
> There are a few blending modes to choose from:
> > **Additive**\
> > This simply adds together the RGB values of the tile and the ones underneath.\
> > This can be used with `:add`.
> 
> > **Multiplicative**\
> > This multiplies the RGB values of the tile and the ones underneath, keeping transparency.\
> > This can be used with `:multiply`.
> 
> > **Subtractive**\
> > This subtracts the RGB values of the tile from the ones underneath, keeping transparency.\
> > This can be used with `:subtract`.
> 
> > **Exclusive OR**\
> > This takes the bitwise XOR of RGB values of the tile and the ones underneath.\
> > XOR is a binary function that takes two binary values, and returns true if one and only one of them are true.\
> > This means the binary representation of the colors are compared per-bit.\
> > This can be used with `:xor`.
> 
> > **Maximal**\
> > This compares each RGB channel of the tile from the ones underneath, and keeps the largest value per channel.\
> > This can be used with `:maximum`.
> 
> > **Minimal**\
> > This compares each RGB channel of the tile from the ones underneath, and keeps the smallest value per channel.\
> > This can be used with `:minimum`.
> 
> There's also a way to clip underlying tiles to the tile, or make all underlying tiles clip away the shape of the tile.\
> You can only show the pixels under the tile with `:mask`, or cut the tile from the pixels underneath with `:cut`.
> > `=tile wall&baba:mask wall&baba:cut`
> > 
> > ![render_2022-07-13_23 28 10](https://user-images.githubusercontent.com/59123926/178853940-9aaaca65-25b8-443d-8951-3b74547c2c2d.gif)

</details>

<details><summary>

### Color Indexing
</summary>

> WIP

</details>