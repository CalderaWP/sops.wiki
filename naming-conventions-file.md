
Each individual project, in its root directory must include a file called "naming-conventions.txt". This document should list the following:

* Plugin Name -- The proper name for the plugin.
* Text domain -- Translation domain. Should be the same as function prefix, but with a dash instead of an underscore.
* Function prefix -- for Caldera Forms addons, this should be cf_unique_slug. For example for the mailchimp add-on it would be `cf_mailchimp.
* Root namespace -- If namespaces are being used, this would be the root namespace, which is always under calerawp. For example, for Caldera Metaplate Core, the root namespace is `calderawp\metaplate\core`.
* Class prefix -- If namespaces are not being used, the class prefix. For example, in Caldera Easy Pods, `Caldera_Easy_Pods`
* Hook Prefix -- The prefix to be used in the names of all filters/actions.

When adding this file to existing projects, some compromises for the sake of backwards-compat are required.

### Examples ###
```
    Plugin Name -- Caldera Easy Pods
    Text domain -- easy-pods
    Function prefix -- cep
    Class prefix - Caldera_Easy_Pods
    Root namespace -- n/a
    Hook Prefix -- caldera_easy_pods
```


```
    Plugin Name -- Caldera Metaplate
    Text domain -- metaplate
    Function prefix -- caldera_metaplate
    Root namespace -- calderawp\metaplate
    Class Prefix -- n/a
```
