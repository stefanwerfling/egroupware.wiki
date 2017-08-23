## Register your own Hook
Any app/code can call your hook, transfer data and return data with **"Call Hook"** (see up).

Add a line in yourapp/setup/setup.php with:

```php
$setup_info['yourapp']['hooks']['myhook'] = 'yourapp_hooks::myhook';
´´´

Next create a file yourapp/inc/class.yourapp_hooks.inc.php: In this file write your class with a static function "myhook".

For exsample:

`class yourapp_hooks {`

   `static public function myhook($hook_data) {`

     ` // your code`

     ` return array(); // return data`

   `}`

`}`

