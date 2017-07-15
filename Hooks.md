# EGroupware Hooks
Short Docu for Hooks.

## Overview
* Call Hook
* Register your own Hook
* eTemplate Hook


## Call Hook
Call a Hook in your Code. "Hooks" provide a method "process" over the first parameter set a string with name of a hook. Retrun value is a array with key appname and value array data.

`<?php`

`// ...`

`$hreturns = Api\Hooks::process('name_of_hook');`

## Register your own Hook
Add a line in yourapp/setup/setup.php with:

`$setup_info['yourapp']['hooks']['myhook'] = 'yourapp_hooks::myhook';`

Next create a file yourapp/inc/class.yourapp_hooks.inc.php: In this file write your class with a static function "myhook".

For exsample:

`class yourapp_hooks {`

   `static public function myhook($hook_data) {`

     ` // your code`

   `}`

`}`


## eTemplate Hook