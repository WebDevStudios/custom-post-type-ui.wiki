## custom-post-type-ui.php

### Action hooks

#### cptui_main_page_start

Since: 1.0.0

Fires inside and at the top of the wrapper for the main plugin landing page.

#### cptui_settings_tabs_after

Since: 1.0.0

Fires inside and at end of the `<h2>` tag for settings tabs area.

### Filter hooks

#### cptui_map_meta_cap

Since: 1.0.0

Filters the map_meta_cap value.

Parameters:

	bool   $value     True.
	string $name      Post type name being registered.
	array  $post_type All parameters for post type registration.

Default value:

	true

#### cptui_user_supports_params

Since 1.0.0

Filters custom supports parameters for 3rd party plugins.

Parameters:

	array  $value     Empty array to add supports keys to.
	string $name      Post type slug being registered.
	array  $post_type Array of post type arguments to be registered.

Default value:

	empty array

#### cptui_pre_register_post_type

Since: 1.0.0

Filters the arguments used for a post type right before registering.

Parameters:

	array  $args Array of arguments to use for registering post type.
	string $value Post type slug to be registered.

Default value:

	Values saved from CPTUI settings.

#### cptui_pre_register_taxonomy

Since 1.0.0

Filters the arguments used for a taxonomy right before registering.

Parameters:

	array  $args Array of arguments to use for registering taxonomy.
	string $value Taxonomy slug to be registered.

Default value:

	Values saved from CPTUI settings.

#### cptui_admin_notice

Since 1.0.0

Filters the custom admin notice for CPTUI.

Parameters:

	string $value            Complete HTML output for notice.
	string $action           Action whose message is being generated.
	string $message          The message to be displayed.
	string $messagewrapstart Beginning wrap HTML.
	string $messagewrapend   Ending wrap HTML.

## post-types.php

### Action hooks

#### cptui_below_post_type_select

Since: 1.1.0

Fires below the post type select input.

Parameters:

	string $value Current post type selected.

#### cptui_before_delete_post_type

Since 1.0.0

Fires before a post type is deleted from our saved options.

Parameters:

	array $data Array of post type data we are deleting.

#### cptui_after_delete_post_type

Since 1.0.0

Fires after a post type is deleted from our saved options.

Parameters:

	array $data Array of post type data that was deleted.

#### cptui_before_update_post_type

Since: 1.0.0

Fires before a post_type is updated to our saved options.

Parameters:

	array $data Array of post_type data we are updating.

#### cptui_after_update_post_type

Since: 1.0.0

Fires after a post type is updated to our saved options.

Parameters:

	array $data Array of post type data that was updated.

### Filter hooks

#### cptui_post_type_submit_select

Since: 1.0.0

Filters the text value to use on the select post type button.

Parameters:

	string $value Text to use for the button.

Default value:

	"Select"

#### cptui_post_type_submit_edit

Since: 1.0.0

Filters the text value to use on the button when editing.

Parameters:

	string $value Text to use for the button.

Default value:

	"Save Post Type"

#### cptui_post_type_submit_delete

Since: 1.0.0

Filters the text value to use on the button when deleting.

Parameters:

	string $value Text to use for the button.

Default value:

	"Delete Post Type"

#### cptui_post_type_submit_add

Since: 1.0.0

Filters the text value to use on the button when adding.

Parameters:

	string $value Text to use for the button.

Default value:

	"Add Post Type"

#### cptui_attach_taxonomies_to_post_type

Since: 1.0.0

Filters the arguments for taxonomies to list for post type association.

Parameters:

	array $value Array of default arguments.

Default value:

	array with a key of public and value of true.

#### cptui_reserved_post_types

Since: 1.0.0

Filters the list of reserved post types to check against.
3rd party plugin authors could use this to prevent duplicate post types.

Parameters:

	array $value Array of post type slugs to forbid.

Default value:

	array with indexes of WordPress core reserved names.

## taxonomies.php

### Action hooks

#### cptui_below_taxonomy_select

Since: 1.1.0

Fires below the taxonomy select input.

Parameters:

	string $value Current taxonomy selected.

#### cptui_before_delete_taxonomy

Since: 1.0.0

Fires before a taxonomy is deleted from our saved options.

Parameters:

	array $data Array of taxonomy data we are deleting.

#### cptui_after_delete_taxonomy

Since: 1.0.0

Fires after a taxonomy is deleted from our saved options.

Parameters:

	array $data Array of taxonomy data that was deleted.

#### cptui_before_update_taxonomy

Since: 1.0.0

Fires before a taxonomy is updated to our saved options.

Parameters:

	array $data Array of taxonomy data we are updating.

#### cptui_after_update_taxonomy

Since: 1.0.0

Fires after a taxonomy is updated to our saved options.

Parameters:

	array $data Array of taxonomy data that was updated.


### Filter hooks

#### cptui_taxonomy_submit_select

Since: 1.0.0

Filters the text value to use on the select taxonomy button.

Parameters:

	string $value Text to use for the button.

Default value:

	"Select"

#### cptui_attach_post_types_to_taxonomy

Since: 1.0.0

Filters the arguments for post types to list for taxonomy association.

Parameters:

	array $value Array of default arguments.

Default value:

	array with a key of public and value of true.

#### cptui_taxonomy_submit_edit

Since: 1.0.0

Filters the text value to use on the button when editing.

Parameters:

	string $value Text to use for the button.

Default value:

	"Save Taxonomy"

#### cptui_taxonomy_submit_delete

Since: 1.0.0

Filters the text value to use on the button when deleting.

Parameters:

	string $value Text to use for the button.

Default value:

	"Delete Taxonomy"

#### cptui_taxonomy_submit_add

Since: 1.0.0

Filters the text value to use on the button when adding.

Parameters:

	string $value Text to use for the button.

Default value:

	"Add Taxonomy"

## support.php

### Action hooks

#### cptui_main_page_before_faq

Since: 1.0.0

Fires at the top of the FAQ/Support page.

#### cptui_main_page_custom_questions

Since: 1.0.0

Fires in the last table cell of the FAQ list.

#### cptui_main_page_after_faq

Since: 1.0.0

Fires at the bottom of the FAQ/Support page.


## listings.php

### Action hooks

#### cptui_before_post_type_listing

Since: 1.1.0

Fires before the listing of registered post type data.

#### cptui_before_taxonomy_listing

Since: 1.1.0

Fires before the listing of registered taxonomy data.

## import_export.php

### Action hooks

#### cptui_import_export_sections

Since 1.2.0

Fires inside the markup for the import/export section.
Allows for more modular control and adding more sections more easily.

Parameters:

	string $tab Current tab being displayed.

### Filter hooks

#### cptui_third_party_post_type_import

Since: 1.2.0

Filters the post type data to import.
Allows third parties to provide their own data dump and import instead of going through our UI.

Parameters:

	bool $value Default to no data.

Default Value:

	false

#### cptui_third_party_taxonomy_import

Since: 1.2.0

Filters the taxonomy data to import.
Allows third parties to provide their own data dump and import instead of going through our UI.

Parameters:

	bool $value Default to no data.

Default Value:

	false

#### cptui_post_type_debug_email

Since 1.2.0

Filters the text value to use on the button when sending debug information.

Parameters:

	string $value Text to use for the button.
	
Default Value:
	
	'Send debug info'
