To use translations in your app define some PHP like this:

```php
<?php
// app/lang/en/messages.php
return [
	'unauthorized' => [
		'manage' => [
			'all' => "You have no access!",
		],
	],
];
```
## Translation for individual authority rules
If you want to customize messages for some model or even for some authority rule define translation like this:

```php
<?php
// app/config/packages/efficiently/authority-controller/config.php
...
$authority->allow('store', 'Article');
...
```

```php
<?php
// app/lang/en/messages.php
return [
	'unauthorized' => [
		'store' => [
			'article' => "Only admin may do this!",
		],
	],
];
```

### Translating custom authority rules
Also translations is available for your custom authority rules:

```php
<?php
// app/config/packages/efficiently/authority-controller/config.php
...
$authority->allow('vote', 'Article');
...
```

```php
<?php
// app/lang/en/messages.php
return [
	'unauthorized' => [
		'vote' => [
			'article' => "Only users which have one or more article may do this!",
		],
	],
];
```

## Variables for translations
Finally you may use `action`(which contain authority rule like 'store') and `subject`(for example 'article') variables in your translation:

```php
<?php
// app/lang/en/messages.php
return [
	'unauthorized' => [
		'manage' => [
			'all' => "You do not have access to :action :subject!",
		],
	],
];
```

Enjoy!