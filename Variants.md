# Table of Contents

***
### Raw Variants
> A raw variant (e.g. direction) can be applied using `{tile}:<var>`, with `var` being a number corresponding to a variant frame.\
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
### Colors
> A tile can be colored in many ways.
> 1. **Palette Index**\
>    A tile can use the render's palette to change its color.
>    _<sup>[Refer to the flags page to see how to change the palette.](./Flags)</sup>_\
>    The syntax for this is `{tile}:<x>/<y>`, with x and y corresponding to a 2d coordinate on the palette image.\
>    The palette defaults to this:
>    > ![palette_default](https://user-images.githubusercontent.com/59123926/178615091-697d664f-dbe2-4e5d-a791-5dbf3bcadd67.png)
> 2. **By Name**\
>    Since remembering all of the color indexes is pretty hard, there are shorthands for popular colors.
>    You can use these in place of a palette index (e.g. `baba:red`).
>    These shorthands are listed in the table below:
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
> 3. **By RGB**\
>    Of course, if you want more than 