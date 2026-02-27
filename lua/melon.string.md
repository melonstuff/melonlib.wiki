**melon.string**
<hr>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/format/sh_stringformat.lua#L19">![link](./images/link.png)</a>   
String manipulation library, think a templating engine
Syntax is simple  
<a href="https://github.com/melonstuff/melonlib/wiki/melon">melon</a>  
  
```lua  
melon.string.Format("{1} {2} {3}", "first", "second", "third")
melon.string.Format("{1.1}", {"value in a table"})
melon.string.Format("{1.key}", {key = "by a key"})
melon.string.Format("{1.key | uppercase}", {key = "by a key"})
melon.string.Format("{uppercase($1)}", "make this uppercase")
melon.string.Format("the following is escaped: {!uppercase($1)}")  
```  
# Members  
<details>  
<summary><h2>melon.string.filters</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/format/sh_stringformat.lua#L27">![link](./images/link.png)</a>   

List of all string filters  
</details>  
  
# Functions  
<details open>  
<summary><h2>melon.string.CallFil</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/format/sh_stringformat.lua#L78">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.string.CallFil()</code>  
  
</details>  
  
<details open>  
<summary><h2>melon.string.Format</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/format/sh_stringformat.lua#L98">![link](./images/link.png)</a>   
<code>melon.string.Format(fmt: [string](https://wiki.facepunch.com/gmod/string), args: [any](https://wiki.facepunch.com/gmod/any)...) -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | fmt | [string](https://wiki.facepunch.com/gmod/string) | String format to use, see [melon.string] for a reference |   
| 2 | args | [any](https://wiki.facepunch.com/gmod/any)... | Any values to be passed to the formatter |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | str | [string](https://wiki.facepunch.com/gmod/string) | Formatted string |   

</details>  

Formats a string using the melonlib formatter  
</details>  
  
<details open>  
<summary><h2>melon.string.ParseArgs</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/format/sh_stringformat.lua#L123">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.string.ParseArgs()</code>  
  
</details>  
  
<details open>  
<summary><h2>melon.string.Qualify</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/format/sh_stringformat.lua#L33">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.string.Qualify()</code>  
  
</details>  
  
<details open>  
<summary><h2>melon.string.QualifyFil</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/format/sh_stringformat.lua#L55">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.string.QualifyFil()</code>  

Extremely unsafe for user input  
</details>  
  
<details open>  
<summary><h2>melon.string.print</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/format/sh_stringformat.lua#L149">![link](./images/link.png)</a>   
<code>melon.string.print(fmt: [string](https://wiki.facepunch.com/gmod/string), args: [any](https://wiki.facepunch.com/gmod/any)...)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | fmt | [string](https://wiki.facepunch.com/gmod/string) | String to be formatted, see [melon.string] for reference |   
| 2 | args | [any](https://wiki.facepunch.com/gmod/any)... | Arguments to be passed to the formatter |   

</details>  

Formats and prints the given format, quick function  
</details>  
  
