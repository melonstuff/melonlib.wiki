**melon.str**
<hr>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_str.lua#L9">![link](./images/link.png)</a>   

Contains string analysis functions  
<a href="https://github.com/melonstuff/melonlib/wiki/melon">melon</a>  
# Functions  
<details open>  
<summary><h2>melon.str.Chars</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_str.lua#L21">![link](./images/link.png)</a>   
<code>melon.str.Chars([string](https://wiki.facepunch.com/gmod/string)) -> [char](https://wiki.facepunch.com/gmod/string), [number](https://wiki.facepunch.com/gmod/number)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | string | [string](https://wiki.facepunch.com/gmod/string) | Input string to iterate over |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | char | [char](https://wiki.facepunch.com/gmod/string) | The current character |   
| 2 | number | [number](https://wiki.facepunch.com/gmod/number) | The current index |   

</details>  

Iterates over a strings contents  
</details>  
  
<details open>  
<summary><h2>melon.str.CompareSub</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_str.lua#L42">![link](./images/link.png)</a>   
<code>melon.str.CompareSub(input: [string](https://wiki.facepunch.com/gmod/string), cmp: [string](https://wiki.facepunch.com/gmod/string), index: [number](https://wiki.facepunch.com/gmod/number)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | input | [string](https://wiki.facepunch.com/gmod/string) | The string to compare with |   
| 2 | cmp | [string](https://wiki.facepunch.com/gmod/string) | The string to check for |   
| 3 | index | [number](https://wiki.facepunch.com/gmod/number) | The starting index |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | bool | [bool](https://wiki.facepunch.com/gmod/boolean) | Was the string found at this index |   

</details>  

Checks if a string is within the given input string at the given index, including that index  
</details>  
  
<details open>  
<summary><h2>melon.str.Split</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_str.lua#L57">![link](./images/link.png)</a>   
<code>melon.str.Split([string](https://wiki.facepunch.com/gmod/string), delimiter: [string](https://wiki.facepunch.com/gmod/string), times?: [number](https://wiki.facepunch.com/gmod/number)) -> [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | string | [string](https://wiki.facepunch.com/gmod/string) | String to split |   
| 2 | delimiter | [string](https://wiki.facepunch.com/gmod/string) | Delimiter to split by |   
| 3 | times? | [number](https://wiki.facepunch.com/gmod/number) | How many times to split the string |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | split | [table](https://wiki.facepunch.com/gmod/table) | The split string |   

</details>  
Splits a string given an arbitrary length delimiter however many times given
Providing nil to times will split infinitely  
</details>  
  
<details open>  
<summary><h2>melon.str.SplitN</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_str.lua#L123">![link](./images/link.png)</a>   
<code>melon.str.SplitN([string](https://wiki.facepunch.com/gmod/string), [number](https://wiki.facepunch.com/gmod/number)) -> [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | string | [string](https://wiki.facepunch.com/gmod/string) | String to split |   
| 2 | number | [number](https://wiki.facepunch.com/gmod/number) | How many chars per sub-string |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | split | [table](https://wiki.facepunch.com/gmod/table) | Output strings |   

</details>  

Splits the input string so N chars are in every sub-string  
</details>  
  
<details open>  
<summary><h2>melon.str.SplitOnce</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_str.lua#L90">![link](./images/link.png)</a>   
<code>melon.str.SplitOnce([string](https://wiki.facepunch.com/gmod/string), delim: [string](https://wiki.facepunch.com/gmod/string)) -> [string](https://wiki.facepunch.com/gmod/string), [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | string | [string](https://wiki.facepunch.com/gmod/string) | String to split |   
| 2 | delim | [string](https://wiki.facepunch.com/gmod/string) | Delimiter to split by |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | lhs | [string](https://wiki.facepunch.com/gmod/string) | The left side of the split |   
| 2 | rhs | [string](https://wiki.facepunch.com/gmod/string) | The right side of the split |   

</details>  

Splits a string once given the arbitrary sized delimiter  
</details>  
  
<details open>  
<summary><h2>melon.str.SplitOnceX</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_str.lua#L107">![link](./images/link.png)</a>   
<code>melon.str.SplitOnceX([string](https://wiki.facepunch.com/gmod/string), delim: [string](https://wiki.facepunch.com/gmod/string)) -> [string](https://wiki.facepunch.com/gmod/string), [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | string | [string](https://wiki.facepunch.com/gmod/string) | String to split |   
| 2 | delim | [string](https://wiki.facepunch.com/gmod/string) | Delimiter to split by |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | rhs | [string](https://wiki.facepunch.com/gmod/string) | The right side of the split |   
| 2 | lhs | [string](https://wiki.facepunch.com/gmod/string) | The left side of the split |   

</details>  
Splits a string once given the arbitrary sized delimiter
Reverses the arguments so the trailing text is always first  
</details>  
  
