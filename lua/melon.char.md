**melon.char**
<hr>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_char.lua#L9">![link](./images/link.png)</a>   

Contains useful functions for matching characters against sets of characters efficiently  
<a href="https://github.com/melonstuff/melonlib/wiki/melon">melon</a>  
# Functions  
<details open>  
<summary><h2>melon.char.IsAlpha</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_char.lua#L108">![link](./images/link.png)</a>   
<code>melon.char.IsAlpha([char](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | char | [char](https://wiki.facepunch.com/gmod/string) | The character to check |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | bool | [bool](https://wiki.facepunch.com/gmod/boolean) | Is this character in the given set |   

</details>  

Is the given character an Alphabetic character  
</details>  
  
<details open>  
<summary><h2>melon.char.IsAlphaNumeric</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_char.lua#L131">![link](./images/link.png)</a>   
<code>melon.char.IsAlphaNumeric([char](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | char | [char](https://wiki.facepunch.com/gmod/string) | The character to check |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | bool | [bool](https://wiki.facepunch.com/gmod/boolean) | Is this character in the given set |   

</details>  

Is the given character an AlphaNumeric character  
</details>  
  
<details open>  
<summary><h2>melon.char.IsHex</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_char.lua#L172">![link](./images/link.png)</a>   
<code>melon.char.IsHex([char](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | char | [char](https://wiki.facepunch.com/gmod/string) | The character to check |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | bool | [bool](https://wiki.facepunch.com/gmod/boolean) | Is this character in the given set |   

</details>  

Is the given character a hexadecimal character, (0-9, a-f, A-F)  
</details>  
  
<details open>  
<summary><h2>melon.char.IsKeyboardSymbol</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_char.lua#L144">![link](./images/link.png)</a>   
<code>melon.char.IsKeyboardSymbol([char](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | char | [char](https://wiki.facepunch.com/gmod/string) | The character to check |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | bool | [bool](https://wiki.facepunch.com/gmod/boolean) | Is this character in the given set |   

</details>  

Is the given character a "keyboard symbol", aka any character enterable through a standard US keyboard  
</details>  
  
<details open>  
<summary><h2>melon.char.IsLower</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_char.lua#L98">![link](./images/link.png)</a>   
<code>melon.char.IsLower([char](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | char | [char](https://wiki.facepunch.com/gmod/string) | The character to check |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | bool | [bool](https://wiki.facepunch.com/gmod/boolean) | Is this character in the given set |   

</details>  

Is the given character an Alphabetical Lower-Case  
</details>  
  
<details open>  
<summary><h2>melon.char.IsNum</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_char.lua#L121">![link](./images/link.png)</a>   
<code>melon.char.IsNum([char](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | char | [char](https://wiki.facepunch.com/gmod/string) | The character to check |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | bool | [bool](https://wiki.facepunch.com/gmod/boolean) | Is this character in the given set |   

</details>  

Is the given character a Numeric character  
</details>  
  
<details open>  
<summary><h2>melon.char.IsUpper</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_char.lua#L88">![link](./images/link.png)</a>   
<code>melon.char.IsUpper([char](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | char | [char](https://wiki.facepunch.com/gmod/string) | The character to check |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | bool | [bool](https://wiki.facepunch.com/gmod/boolean) | Is this character in the given set |   

</details>  

Is the given character an Alphabetical Upper-Case  
</details>  
  
<details open>  
<summary><h2>melon.char.IsWhitespace</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_char.lua#L160">![link](./images/link.png)</a>   
<code>melon.char.IsWhitespace([char](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | char | [char](https://wiki.facepunch.com/gmod/string) | The character to check |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | bool | [bool](https://wiki.facepunch.com/gmod/boolean) | Is this character in the given set |   

</details>  

Is the given character a whitespace character  
</details>  
  
<details open>  
<summary><h2>melon.char.Range</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_char.lua#L39">![link](./images/link.png)</a>   
<code>melon.char.Range(from: [char](https://wiki.facepunch.com/gmod/string), to: [char](https://wiki.facepunch.com/gmod/string)) -> [fn](https://wiki.facepunch.com/gmod/function)(from: [char](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | from | [char](https://wiki.facepunch.com/gmod/string) | The starting character |   
| 2 | to | [char](https://wiki.facepunch.com/gmod/string) | The ending character |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | match | [fn](https://wiki.facepunch.com/gmod/function)(from: [char](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean) | The generated function |   

</details>  

Creates a new function that checks if the given char is within the two given codepoints inclusively  
</details>  
  
<details open>  
<summary><h2>melon.char.Ranges</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_char.lua#L60">![link](./images/link.png)</a>   
<code>melon.char.Ranges(ranges: [table](https://wiki.facepunch.com/gmod/table)<[fn](https://wiki.facepunch.com/gmod/function)(ranges: [char](https://wiki.facepunch.com/gmod/string))>, intersects?: [bool](https://wiki.facepunch.com/gmod/boolean)) -> [fn](https://wiki.facepunch.com/gmod/function)(ranges: [char](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | ranges | [table](https://wiki.facepunch.com/gmod/table)<[fn](https://wiki.facepunch.com/gmod/function)(ranges: [char](https://wiki.facepunch.com/gmod/string))> | Table of functions to check against |   
| 2 | intersects? | [bool](https://wiki.facepunch.com/gmod/boolean) | Should the checking requirement match only if its in all ranges |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | match | [fn](https://wiki.facepunch.com/gmod/function)(ranges: [char](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean) | The generated function |   

</details>  
Creates a new function that checks if the given character is in the given ranges
If intersects is true, checks if its in all ranges  
</details>  
  
<details open>  
<summary><h2>melon.char.Set</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_char.lua#L19">![link](./images/link.png)</a>   
<code>melon.char.Set(chars: [char](https://wiki.facepunch.com/gmod/string)...) -> [fn](https://wiki.facepunch.com/gmod/function)(chars: [char](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | chars | [char](https://wiki.facepunch.com/gmod/string)... | All specific characters to match against |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | match | [fn](https://wiki.facepunch.com/gmod/function)(chars: [char](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean) | The generated function |   

</details>  

Creates a new function that checks against the given characters  
</details>  
  
