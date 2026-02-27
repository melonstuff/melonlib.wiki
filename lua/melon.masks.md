**melon.masks**
<hr>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/thirdparty/cl_melons_masks.lua#L18">![link](./images/link.png)</a>   
An alternative to stencils that samples a texture
For reference:
The destination is what is being masked, so a multi stage gradient or some other complex stuff
The source is the text, or the thing with alpha  
<a href="https://github.com/melonstuff/melonlib/wiki/melon">melon</a>  
# Functions  
<details open>  
<summary><h2>melon.masks.And</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/thirdparty/cl_melons_masks.lua#L92">![link](./images/link.png)</a>   
<code>melon.masks.And(kind: [melon.masks.KIND_](melon.masks.KIND_))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | kind | [melon.masks.KIND_](melon.masks.KIND_) | The kind of mask this is, remember this is not a number enum |   

</details>  
Renders the given kind of mask and continues the mask render
This can be used to layer masks
This must be called post <a href="https://github.com/melonstuff/melonlib/wiki/melon.masks#melonmaskssource">melon.masks.Source</a>
You still need to call End  
</details>  
  
<details open>  
<summary><h2>melon.masks.End</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/thirdparty/cl_melons_masks.lua#L120">![link](./images/link.png)</a>   
<code>melon.masks.End(kind: [melon.masks.KIND_](melon.masks.KIND_), x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number), w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | kind | [melon.masks.KIND_](melon.masks.KIND_) | The kind of mask this is, remember this is not a number enum |   
| 2 | x | [number](https://wiki.facepunch.com/gmod/number) | The x coordinate to render the rectangle at, defaults to 0 |   
| 3 | y | [number](https://wiki.facepunch.com/gmod/number) | The y coordinate to render the rectangle at, defaults to 0 |   
| 4 | w | [number](https://wiki.facepunch.com/gmod/number) | The width of the rectangle to render |   
| 5 | h | [number](https://wiki.facepunch.com/gmod/number) | The height of the rectangle to render |   

</details>  
Stops the source render and renders everything finally
See the module declaration for an explaination  
</details>  
  
<details open>  
<summary><h2>melon.masks.EndToTexture</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/thirdparty/cl_melons_masks.lua#L151">![link](./images/link.png)</a>   
<code>melon.masks.EndToTexture(tex: [ITexture](https://wiki.facepunch.com/gmod/ITexture), kind: [melon.masks.KIND_](melon.masks.KIND_))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | tex | [ITexture](https://wiki.facepunch.com/gmod/ITexture) |  |   
| 2 | kind | [melon.masks.KIND_](melon.masks.KIND_) | The kind of mask this is, remember this is not a number enum |   

</details>  

Stops the source render and renders everything to the given ITexture  
</details>  
  
<details open>  
<summary><h2>melon.masks.Source</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/thirdparty/cl_melons_masks.lua#L73">![link](./images/link.png)</a>   
<code>melon.masks.Source()</code>  
Stops the destination render
Whats between this and the `melon.masks.End` call is the source
See the module declaration for an explaination  
</details>  
  
<details open>  
<summary><h2>melon.masks.Start</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/thirdparty/cl_melons_masks.lua#L60">![link](./images/link.png)</a>   
<code>melon.masks.Start()</code>  
Starts the mask destination render
Whats between this and the `melon.masks.Source` call is the destination
See the module declaration for an explaination  
</details>  
  
# Enumerations  
<details>  
<summary><h2>melon.masks.KIND_</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/thirdparty/cl_melons_masks.lua#L49">![link](./images/link.png)</a>   

Determines the type of mask were rendering  
| Name | Description |   
| --- | --- |   
| KIND_CUT | Cuts the source out of the destination |   
| KIND_STAMP | Cuts the destination out of the source |   
</details>  
  
