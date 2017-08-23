## eTemplate Hook

Overview flow:
[[images/etemplatehooks.png|eTemplate Hooks]]

## etemplate exec hook
The "exec" of a template render this and return to browser. You can hook the "exec" and change data array before return to browser.

**First** register the hook (see [[Register your own Hook|Hooks-Register your own Hook]]):

```php
$setup_info['myapp']['hooks']['etemplate2_before_exec'] = 'myapp::my_exec_hooks';
```

**Next** define hook work with data arry:

```php
static public function my_exec_hooks($hook_data=null) {

}
```