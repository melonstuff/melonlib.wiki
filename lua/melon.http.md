**melon.http**
<hr>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_delay_http.lua#L10)   

HTTP wrapper that runs http requests when available  
[melon](https://github.com/melonstuff/melonlib/wiki/melon)  
# Functions  
<details open>  
<summary><h2>melon.http.Generator</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_delay_http.lua#L37) ![internal](./images/internal.png)   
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
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_delay_http.lua#L82)   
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
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_delay_http.lua#L94)   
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
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_delay_http.lua#L70)   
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
  
