**melon.http**
<hr>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_delay_http.lua#L10">![link](./images/link.png)</a>   

HTTP wrapper that runs http requests when available  
<a href="https://github.com/melonstuff/melonlib/wiki/melon">melon</a>  
# Functions  
<details open>  
<summary><h2>melon.http.Generator</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_delay_http.lua#L37">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.http.Generator(type: [string](https://wiki.facepunch.com/gmod/string)) -> [fn](https://wiki.facepunch.com/gmod/function)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | type | [string](https://wiki.facepunch.com/gmod/string) | Type of HTTP request, POST, HEAD, GET, ect |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | fn | [fn](https://wiki.facepunch.com/gmod/function) | Function that calls the given request using [melon.HTTP] |   

</details>  

Generates a new function to create a request of the given type  
</details>  
  
<details open>  
<summary><h2>melon.http.Get</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_delay_http.lua#L82">![link](./images/link.png)</a>   
<code>melon.http.Get(url: [string](https://wiki.facepunch.com/gmod/string), onsuccess: [fn](https://wiki.facepunch.com/gmod/function), onfailure: [fn](https://wiki.facepunch.com/gmod/function), headers: [table](https://wiki.facepunch.com/gmod/table))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | url | [string](https://wiki.facepunch.com/gmod/string) | URL to make the request to |   
| 2 | onsuccess | [fn](https://wiki.facepunch.com/gmod/function) | Callback to run on success, gets same as http.Post |   
| 3 | onfailure | [fn](https://wiki.facepunch.com/gmod/function) | Callback to run on failure, gets same as http.Post |   
| 4 | headers | [table](https://wiki.facepunch.com/gmod/table) | URL to make the request to |   

</details>  

Make a GET request with melon.HTTP  
</details>  
  
<details open>  
<summary><h2>melon.http.Head</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_delay_http.lua#L94">![link](./images/link.png)</a>   
<code>melon.http.Head(url: [string](https://wiki.facepunch.com/gmod/string), onsuccess: [fn](https://wiki.facepunch.com/gmod/function), onfailure: [fn](https://wiki.facepunch.com/gmod/function), headers: [table](https://wiki.facepunch.com/gmod/table))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | url | [string](https://wiki.facepunch.com/gmod/string) | URL to make the request to |   
| 2 | onsuccess | [fn](https://wiki.facepunch.com/gmod/function) | Callback to run on success, gets same as http.Post |   
| 3 | onfailure | [fn](https://wiki.facepunch.com/gmod/function) | Callback to run on failure, gets same as http.Post |   
| 4 | headers | [table](https://wiki.facepunch.com/gmod/table) | URL to make the request to |   

</details>  

Make a HEAD request with melon.HTTP  
</details>  
  
<details open>  
<summary><h2>melon.http.Post</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_delay_http.lua#L70">![link](./images/link.png)</a>   
<code>melon.http.Post(url: [string](https://wiki.facepunch.com/gmod/string), onsuccess: [fn](https://wiki.facepunch.com/gmod/function), onfailure: [fn](https://wiki.facepunch.com/gmod/function), headers: [table](https://wiki.facepunch.com/gmod/table))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | url | [string](https://wiki.facepunch.com/gmod/string) | URL to make the request to |   
| 2 | onsuccess | [fn](https://wiki.facepunch.com/gmod/function) | Callback to run on success, gets same as http.Post |   
| 3 | onfailure | [fn](https://wiki.facepunch.com/gmod/function) | Callback to run on failure, gets same as http.Post |   
| 4 | headers | [table](https://wiki.facepunch.com/gmod/table) | URL to make the request to |   

</details>  

Make a POST request with melon.HTTP  
</details>  
  
