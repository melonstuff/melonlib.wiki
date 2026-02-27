**melon.thirdparty.RoundedBoxes**
<hr>
   
> [!IMPORTANT]  
> This module is undocumented, realm information might not be accurate.  
  
<a href="https://github.com/melonstuff/melonlib/wiki/melon.thirdparty">melon.thirdparty</a>  
# Functions  
<details open>  
<summary><h2>melon.thirdparty.RoundedBoxes.RoundedBox</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/thirdparty/cl_melons_rounded_boxes.lua#L52">![link](./images/link.png)</a>   
<code>melon.thirdparty.RoundedBoxes.RoundedBox(radius: [number](https://wiki.facepunch.com/gmod/number), x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number), w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number), bl: [number](https://wiki.facepunch.com/gmod/number), tl: [number](https://wiki.facepunch.com/gmod/number), tr: [number](https://wiki.facepunch.com/gmod/number), br: [number](https://wiki.facepunch.com/gmod/number), detail: [number](https://wiki.facepunch.com/gmod/number)) -> [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | radius | [number](https://wiki.facepunch.com/gmod/number) | Radius of the rounded box |   
| 2 | x | [number](https://wiki.facepunch.com/gmod/number) | X position of the box |   
| 3 | y | [number](https://wiki.facepunch.com/gmod/number) | Y position of the box |   
| 4 | w | [number](https://wiki.facepunch.com/gmod/number) | W of the box |   
| 5 | h | [number](https://wiki.facepunch.com/gmod/number) | H of the box |   
| 6 | bl | [number](https://wiki.facepunch.com/gmod/number) | Should the bottom left be rounded independently, if so how much |   
| 7 | tl | [number](https://wiki.facepunch.com/gmod/number) | Should the top left be rounded independently, if so how much |   
| 8 | tr | [number](https://wiki.facepunch.com/gmod/number) | Should the top right be rounded independently, if so how much |   
| 9 | br | [number](https://wiki.facepunch.com/gmod/number) | Should the bottom right be rounded independently, if so how much |   
| 10 | detail | [number](https://wiki.facepunch.com/gmod/number) | Number of vertices to put on edges, defaults to 1 for perfect quality, raise this number for how many vertices to skip. |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | poly | [table](https://wiki.facepunch.com/gmod/table) | Polygon to be drawn with surface.DrawPoly |   

</details>  

Generates a rounded box polygon  
  
```lua  
local mat = Material("vgui/gradient-l")
local PANEL = vgui.Register("RoundedGradient", {}, "Panel")
function PANEL:PerformLayout(w, h)
    self.background = melon.thirdparty.RoundedBoxes.RoundedBox(w / 4, 0, 0, w, h)
end
function PANEL:Paint(w, h)
    draw.NoTexture()
    surface.SetDrawColor(0, 89, 161)
    surface.DrawPoly(self.background)
    surface.SetMaterial(mat)
    surface.SetDrawColor(0, 140, 255)
    surface.DrawPoly(self.background)
end  
```  
</details>  
  
