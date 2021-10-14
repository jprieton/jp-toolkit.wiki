> **Important:** This documentation is still under construction, methods and/or properties may be missing or not fully documented

<br>


```php
do_action("{$prefix}_get_template_part", string $slug, string|null $name, array $templates, array $args);
```

Fires before a template part is loaded.

## Description

The dynamic portion of the hook name, `$prefix`, refers to the prefix defined on Template class.

## Parameters

`$slug`
	*(string)*	The slug name for the generic template. 										 								

`$name`
	*(string|null)*	The name of the specialized template. 										 								

`$args`
	*(array)*	Additional arguments passed to the template. 										 								

<br>

## See Also

* [Template class](https://github.com/jprieton/jp-toolkit-html-helper/wiki/Template-class)

<br>

## Change log
| Version | Description |
| ------- | ----------- |
| 1.2.0   | Introduced  |
