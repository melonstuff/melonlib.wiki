**melon.colors**
<hr>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_colors.lua#L10">![link](./images/link.png)</a>   

Handles color modification and other things  
<a href="https://github.com/melonstuff/melonlib/wiki/melon">melon</a>  
# Functions  
<details open>  
<summary><h2>melon.colors.Alpha</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_colors.lua#L175">![link](./images/link.png)</a>   
<code>melon.colors.Alpha(color: [Color](https://wiki.facepunch.com/gmod/Color), alpha: [number](https://wiki.facepunch.com/gmod/number)) -> [Color](https://wiki.facepunch.com/gmod/Color)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | color | [Color](https://wiki.facepunch.com/gmod/Color) | The color |   
| 2 | alpha | [number](https://wiki.facepunch.com/gmod/number) | The wanted alpha |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | color | [Color](https://wiki.facepunch.com/gmod/Color) | The new, modified color |   

</details>  

Creates a quick copy of the given color with the alpha given  
</details>  
  
<details open>  
<summary><h2>melon.colors.Copy</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_colors.lua#L20">![link](./images/link.png)</a>   
<code>melon.colors.Copy(original: [Color](https://wiki.facepunch.com/gmod/Color)) -> [Color](https://wiki.facepunch.com/gmod/Color)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | original | [Color](https://wiki.facepunch.com/gmod/Color) | To color |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | new | [Color](https://wiki.facepunch.com/gmod/Color) | New color object |   

</details>  

Returns a new invalidlink(Color) thats a copy of the original given  
</details>  
  
<details open>  
<summary><h2>melon.colors.CopyShallow</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_colors.lua#L38">![link](./images/link.png)</a>   
<code>melon.colors.CopyShallow(original: [Color](https://wiki.facepunch.com/gmod/Color)) -> [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | original | [Color](https://wiki.facepunch.com/gmod/Color) | To color |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | new | [table](https://wiki.facepunch.com/gmod/table) | New color |   

</details>  
Returns a new table thats a copy of the original given,
same as <a href="https://github.com/melonstuff/melonlib/wiki/melon.colors#meloncolorscopy">melon.colors.Copy</a> but without the metatable  
</details>  
  
<details open>  
<summary><h2>melon.colors.FC</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_colors.lua#L212">![link](./images/link.png)</a>   
> [!NOTE]  
> This is an alias of [melon.colors.FastColor](https://github.com/melonstuff/melonlib/wiki/melon.colors#meloncolorsfastcolor)   
</details>  
  
<details open>  
<summary><h2>melon.colors.FastColor</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_colors.lua#L195">![link](./images/link.png)</a>   
<code>melon.colors.FastColor(r: [number](https://wiki.facepunch.com/gmod/number), g: [number](https://wiki.facepunch.com/gmod/number), b: [number](https://wiki.facepunch.com/gmod/number), a: [number](https://wiki.facepunch.com/gmod/number)) -> [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | r | [number](https://wiki.facepunch.com/gmod/number) | The red component |   
| 2 | g | [number](https://wiki.facepunch.com/gmod/number) | The red component |   
| 3 | b | [number](https://wiki.facepunch.com/gmod/number) | The red component |   
| 4 | a | [number](https://wiki.facepunch.com/gmod/number) | The red component |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | color | [table](https://wiki.facepunch.com/gmod/table) | The new fake color |   

</details>  

Creates a color without the color metatable  
</details>  
  
<details open>  
<summary><h2>melon.colors.FromHex</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_colors.lua#L117">![link](./images/link.png)</a>   
<code>melon.colors.FromHex(hex: [string](https://wiki.facepunch.com/gmod/string)) -> [Color](https://wiki.facepunch.com/gmod/Color)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | hex | [string](https://wiki.facepunch.com/gmod/string) | Hex color |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | col | [Color](https://wiki.facepunch.com/gmod/Color) | New color object |   

</details>  

Converts a hex color of 3, 4, 6 or 8 characters into a invalidlink(Color) object  
</details>  
  
<details open>  
<summary><h2>melon.colors.Is</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_colors.lua#L254">![link](./images/link.png)</a>   
> [!NOTE]  
> This is an alias of [melon.colors.IsColor](https://github.com/melonstuff/melonlib/wiki/melon.colors#meloncolorsiscolor)   
</details>  
  
<details open>  
<summary><h2>melon.colors.IsColor</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_colors.lua#L240">![link](./images/link.png)</a>   
<code>melon.colors.IsColor([any](https://wiki.facepunch.com/gmod/any)) -> [bool](https://wiki.facepunch.com/gmod/boolean)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | any | [any](https://wiki.facepunch.com/gmod/any) | Value to check |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | bool | [bool](https://wiki.facepunch.com/gmod/boolean) | Is this a color |   

</details>  

Checks if the given object qualifies as an engine-readable color  
</details>  
  
<details open>  
<summary><h2>melon.colors.IsLight</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_colors.lua#L91">![link](./images/link.png)</a>   
<code>melon.colors.IsLight(col: [Color](https://wiki.facepunch.com/gmod/Color)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | col | [Color](https://wiki.facepunch.com/gmod/Color) | Color to check |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | dark | [bool](https://wiki.facepunch.com/gmod/boolean) | Is the color light or dark |   

</details>  

Get if a color is dark or light, primarily for dynamic text colors  
</details>  
  
<details open>  
<summary><h2>melon.colors.Lerp</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_colors.lua#L57">![link](./images/link.png)</a>   
<code>melon.colors.Lerp(amt: [number](https://wiki.facepunch.com/gmod/number), from: [Color](https://wiki.facepunch.com/gmod/Color), to: [Color](https://wiki.facepunch.com/gmod/Color)) -> [Color](https://wiki.facepunch.com/gmod/Color)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | amt | [number](https://wiki.facepunch.com/gmod/number) | Amount to interpolate by |   
| 2 | from | [Color](https://wiki.facepunch.com/gmod/Color) | From color |   
| 3 | to | [Color](https://wiki.facepunch.com/gmod/Color) | To color |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | new | [Color](https://wiki.facepunch.com/gmod/Color) | New color object |   

</details>  

Returns a new invalidlink(Color) thats interpolated by from/to  
</details>  
  
<details open>  
<summary><h2>melon.colors.LerpMod</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_colors.lua#L75">![link](./images/link.png)</a>   
<code>melon.colors.LerpMod(amt: [number](https://wiki.facepunch.com/gmod/number), mod: [Color](https://wiki.facepunch.com/gmod/Color), to: [Color](https://wiki.facepunch.com/gmod/Color))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | amt | [number](https://wiki.facepunch.com/gmod/number) | Amount to interpolate by |   
| 2 | mod | [Color](https://wiki.facepunch.com/gmod/Color) | Color to modify |   
| 3 | to | [Color](https://wiki.facepunch.com/gmod/Color) | To color |   

</details>  

Modifies the given color for optimization reasons, be careful.  
</details>  
  
<details open>  
<summary><h2>melon.colors.Lighten</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_colors.lua#L223">![link](./images/link.png)</a>   
<code>melon.colors.Lighten(color: [Color](https://wiki.facepunch.com/gmod/Color), amt: [number](https://wiki.facepunch.com/gmod/number)) -> [Color](https://wiki.facepunch.com/gmod/Color)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | color | [Color](https://wiki.facepunch.com/gmod/Color) | The color to lighten |   
| 2 | amt | [number](https://wiki.facepunch.com/gmod/number) | How much to lighten the color |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | color | [Color](https://wiki.facepunch.com/gmod/Color) | The new, lightened color |   

</details>  

Lightens a color linearly and returns a new color  
</details>  
  
<details open>  
<summary><h2>melon.colors.Rainbow</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_colors.lua#L104">![link](./images/link.png)</a>   
<code>melon.colors.Rainbow(mul: [number](https://wiki.facepunch.com/gmod/number), offset: [number](https://wiki.facepunch.com/gmod/number)) -> [Color](https://wiki.facepunch.com/gmod/Color)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | mul | [number](https://wiki.facepunch.com/gmod/number) | Number to multiply time by, optional |   
| 2 | offset | [number](https://wiki.facepunch.com/gmod/number) | Hue to offset the time by |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | color | [Color](https://wiki.facepunch.com/gmod/Color) | Rainbow color |   

</details>  

Generates a consistent rainbow color  
</details>  
  
<details open>  
<summary><h2>melon.colors.ToHex</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_colors.lua#L147">![link](./images/link.png)</a>   
<code>melon.colors.ToHex(color: [Color](https://wiki.facepunch.com/gmod/Color)) -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | color | [Color](https://wiki.facepunch.com/gmod/Color) | Real Color |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | hex | [string](https://wiki.facepunch.com/gmod/string) | Hex Color Output |   

</details>  

Converts a Color to a hex color of 3, 4, 6 or 8 chars  
</details>  
  
