Coding best practices are defined by the following documents:

* [https://make.wordpress.org/core/handbook/coding-standards/](https://make.wordpress.org/core/handbook/coding-standards/)
* https://make.wordpress.org/core/handbook/coding-standards/css/
* https://make.wordpress.org/core/handbook/coding-standards/html/
* https://make.wordpress.org/core/handbook/coding-standards/javascript/
* https://make.wordpress.org/core/handbook/coding-standards/php/
* https://developer.wordpress.org/plugins/
* https://10up.github.io/Engineering-Best-Practices/

Certain practices and standards are highlighted, and expanded upon below.

### Inline Documentation
Inline documentation is not optional at any stage in development, or for any type of code. No commits should be made without proper inline documentation. Your IDE should be doing most of this work for you anyway.

The standard is defined at: https://make.wordpress.org/core/handbook/inline-documentation-standards/

### Proper Prefixing ###
See [naming-conventions-file](naming-conventions-file)

### Translation Friendliness
All plugins should be translation-friendly. Every text string, including those in JavaScript must be translation-friendly.

See: http://ottopress.com/2012/internationalization-youre-probably-doing-it-wrong/
### Validation & Sanitization ###

Validating all user submitted data before it enters the database, as well as escaping all data from user input or from the database before outputting it as HTML, is extremely important. Special attention should be paid to late escaping data.

Pay extra attention to the security sections of the documents listed above, specifically:

* https://10up.github.io/Engineering-Best-Practices/php/#security
* https://developer.wordpress.org/plugins/security/

As well as these excellent documents on data validation and sanitization:

* http://vip.wordpress.com/2014/06/20/the-importance-of-escaping-all-the-things/
* http://vip.wordpress.com/documentation/best-practices/security/validating-sanitizing-escaping/
* http://codex.wordpress.org/Data_Validation

### Reduction Of Redundancy
Whenever possible a function should be created to avoid cutting and pasting identical code, or code that is of a similar purpose. There are many purposes for this requirement, these reasons include, but are not limited to:

* It forces developers to adhere to the sacred DRY (don't repeat yourself) principle, which leads to better code.
* It create a single entry point for validation, and sanitization of data.
* It simplifies refactoring as well the creation and implementation of custom systems.

In some cases this can lead to simple functions that wrap core functions. For example, consider a function such as this:

```php
	/**
	 * Get a single Easy Pods' settings.
	 *
	 * @since 0.1.0
	 *
	 * @param string $easy_pod_id ID of Easy Pod
	 *
	 * @return bool Returns true if updated, false if not
	 */
	function cep_get_easy_pod( $easy_pod_id ) {
		return get_option( $easy_pod_id );
	}
```

This function does replicate core functionality, but as opposed to using `get_option( $easy_pod_id )` directly in code, it is now very easy to globally apply a change to how data is stored, as well as to add a filter, or additional validation every time this data is returned.
