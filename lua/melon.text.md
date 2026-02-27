**melon.text**
<hr>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_text.lua#L10">![link](./images/link.png)</a>   

Misc text handling functions  
<a href="https://github.com/melonstuff/melonlib/wiki/melon">melon</a>  
# Functions  
<details open>  
<summary><h2>melon.text.AddDelimiter</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_text.lua#L21">![link](./images/link.png)</a>   
<code>melon.text.AddDelimiter(delimiter: [char](https://wiki.facepunch.com/gmod/string))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | delimiter | [char](https://wiki.facepunch.com/gmod/string) | Character to count as a delimiter |   

</details>  

Adds a delimiter for string splitting, wrapping, selection, etc  
</details>  
  
<details open>  
<summary><h2>melon.text.Ellipses</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_text.lua#L109">![link](./images/link.png)</a>   
<code>melon.text.Ellipses(text: [string](https://wiki.facepunch.com/gmod/string), font: [string](https://wiki.facepunch.com/gmod/string), w: [number](https://wiki.facepunch.com/gmod/number)) -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | text | [string](https://wiki.facepunch.com/gmod/string) | Text to cut |   
| 2 | font | [string](https://wiki.facepunch.com/gmod/string) | Font to scale the text with |   
| 3 | w | [number](https://wiki.facepunch.com/gmod/number) | Maximum width of the text |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | text | [string](https://wiki.facepunch.com/gmod/string) | Cut text |   

</details>  
Crops text and ends it with ... if it fills the given width or more.
VERY SLOW, cache this result.  
</details>  
  
<details open>  
<summary><h2>melon.text.Wrap</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_text.lua#L43">![link](./images/link.png)</a>   
<code>melon.text.Wrap(text: [string](https://wiki.facepunch.com/gmod/string), font: [string](https://wiki.facepunch.com/gmod/string), w: [number](https://wiki.facepunch.com/gmod/number), x: [number](https://wiki.facepunch.com/gmod/number), notrim: [bool](https://wiki.facepunch.com/gmod/boolean)) -> [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | text | [string](https://wiki.facepunch.com/gmod/string) | String to process |   
| 2 | font | [string](https://wiki.facepunch.com/gmod/string) | Font of the text |   
| 3 | w | [number](https://wiki.facepunch.com/gmod/number) | Maximum width of the wrapped text |   
| 4 | x | [number](https://wiki.facepunch.com/gmod/number) | Optional, Starting X pos of the text |   
| 5 | notrim | [bool](https://wiki.facepunch.com/gmod/boolean) | Optional, Dont trim the left of each line |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | lines | [table](https://wiki.facepunch.com/gmod/table) | Table of all lines wrapped |   

</details>  
Wraps the given text based on newlines and text width, breaks word if it cant resolve a better way.
VERY SLOW, cache this result.  
</details>  
  
