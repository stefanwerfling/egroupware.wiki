# EGroupware Hooks
Short Docu for Hooks.

## Overview
* [[Call Hook|Hooks-Call Hook]]
* Register your own Hook
* eTemplate Hook


## Call Hook
Call a Hook in your Code. 

"Hooks" provide a method **"process"** and call all hooks by location. Over the first parameter set a string with name of a hook. Retrun value is a array with key appname and value array data.
When set on the first parameter a array, then set as key "location" a hookname.

`<?php`

`// ...`

`$hreturns = Api\Hooks::process('name_of_hook');`

`// or`

`$hreturns = Api\Hooks::process(array(`

`'location' => 'name_of_hook', `

`'key2' => 'more data'`

`));`



Use **"single"** method and call only one hook by app:

`$hreturn = Api\Hooks::single('name_of_hook', 'myapp');`



## Register your own Hook
Any app/code can call your hook, transfer data and return data with **"Call Hook"** (see up).

Add a line in yourapp/setup/setup.php with:

`$setup_info['yourapp']['hooks']['myhook'] = 'yourapp_hooks::myhook';`

Next create a file yourapp/inc/class.yourapp_hooks.inc.php: In this file write your class with a static function "myhook".

For exsample:

`class yourapp_hooks {`

   `static public function myhook($hook_data) {`

     ` // your code`

     ` return array(); // return data`

   `}`

`}`


## eTemplate Hook

Overview flow:
![](https://github.com/stefanwerfling/egroupware_docufiles/raw/master/etemplatehooks.png)