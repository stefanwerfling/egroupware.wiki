# EGroupware Hooks
Short Docu for Hooks.

## Overview
* Call Hook
* Register your own Hook
* eTemplate Hook


## Call Hook
Call a Hook in your Code. "Hooks" provide a method "process" over the first parameter set a string with name of a hook. Retrun value is a array with key appname and value array data.

`<?php

// ...

$hreturns = Api\Hooks::process('name_of_hook');`

## Register your own Hook

## eTemplate Hook