
Each individual project, in its root directory must include a file called "naming-conventions.txt". This document should list the following:

* Plugin Name -- The proper name for the plugin.
* Text domain -- Translation domain. Should be the same as function prefix, but with a dash instead of an underscore.
* function prefix -- for Caldera Forms addons, this should be cf_unique_slug. For example for the mailchimp add-on it would be `cf_mailchimp.
* root namespace -- If namespaces are being used, this would be the root namespace, which is always under calerawp. For example, for Caldera Metaplate Core, the root namespace is `calderawp\metaplate\core`.