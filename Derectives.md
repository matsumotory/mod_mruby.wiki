# Derective and Hook Functions

## Derective

The Derective which be implemented by mod_mruby is as follows. 

Derective                    |Hook Function               |Hook Ordering
-----------------------------|----------------------------|---------------------
mrubyPostReadRequestFirst    |ap_hook_post_read_request   |APR_HOOK_FIRST
mrubyPostReadRequestMiddle   |ap_hook_post_read_request   |APR_HOOK_MIDDLE
mrubyPostReadRequestLast     |ap_hook_post_read_request   |APR_HOOK_LAST
mrubyQuickHandlerFirst       |ap_hook_quick_handler       |APR_HOOK_FIRST
mrubyQuickHandlerMiddle      |ap_hook_quick_handler       |APR_HOOK_MIDDLE
mrubyQuickHandlerLast        |ap_hook_quick_handler       |APR_HOOK_LAST
mrubyTranslateNameFirst      |ap_hook_translate_name      |APR_HOOK_FIRST
mrubyTranslateNameMiddle     |ap_hook_translate_name      |APR_HOOK_MIDDLE
mrubyTranslateNameLast       |ap_hook_translate_name      |APR_HOOK_LAST
mrubyMapToStorageFirst       |ap_hook_map_to_storage      |APR_HOOK_FIRST
mrubyMapToStorageMiddle      |ap_hook_map_to_storage      |APR_HOOK_MIDDLE
mrubyMapToStorageLast        |ap_hook_map_to_storage      |APR_HOOK_LAST
mrubyAccessCheckerFirst      |ap_hook_access_checker      |APR_HOOK_FIRST
mrubyAccessCheckerMiddle     |ap_hook_access_checker      |APR_HOOK_MIDDLE
mrubyAccessCheckerLast       |ap_hook_access_checker      |APR_HOOK_LAST
mrubyCheckUserIdFirst        |ap_hook_check_user_id       |APR_HOOK_FIRST
mrubyCheckUserIdMiddle       |ap_hook_check_user_id       |APR_HOOK_MIDDLE
mrubyCheckUserIdLast         |ap_hook_check_user_id       |APR_HOOK_LAST
mrubyAuthCheckerFirst        |ap_hook_auth_checker        |APR_HOOK_FIRST
mrubyAuthCheckerMiddle       |ap_hook_auth_checker        |APR_HOOK_MIDDLE
mrubyAuthCheckerLast         |ap_hook_auth_checker        |APR_HOOK_LAST
mrubyFixupsFirst             |ap_hook_fixups              |APR_HOOK_FIRST
mrubyFixupsMiddle            |ap_hook_fixups              |APR_HOOK_MIDDLE
mrubyFixupsLast              |ap_hook_fixups              |APR_HOOK_LAST
mrubyInsertFilterFirst       |ap_hook_insert_filter       |APR_HOOK_FIRST
mrubyInsertFilterMiddle      |ap_hook_insert_filter       |APR_HOOK_MIDDLE
mrubyInsertFilterLast        |ap_hook_insert_filter       |APR_HOOK_LAST
mrubyHandler                 |ap_hook_handler             |APR_HOOK_REALLY_FIRST
mrubyLogTransactionFirst     |ap_hook_log_transaction     |APR_HOOK_FIRST
mrubyLogTransactionMiddle    |ap_hook_log_transaction     |APR_HOOK_MIDDLE
mrubyLogTransactionLast      |ap_hook_log_transaction     |APR_HOOK_LAST

### Hook Ordering

* APR_HOOK_REALLY_FIRST ・・・ run this hook first, before ANYTHING

* APR_HOOK_FIRST ・・・ run this hook first

* APR_HOOK_MIDDLE ・・・ run this hook somewhere

* APR_HOOK_LAST ・・・ run this hook after every other hook which is defined

* APR_HOOK_REALLY_LAST ・・・ run this hook last, after EVERYTHING

## Hook Functions

#### About VOID, RUN_ALL and RUN_FIRST
* VOID ・・・ Implement a hook that has no return code, and therefore runs all of the registered functions.

* RUN_ALL ・・・ Implement a hook that runs until one of the functions returns something other than OK or DECLINE.

* RUN_FIRST ・・・  Implement a hook that runs until the first function returns something other than the value of decline.

### (RUN_ALL) ap_hook_post_read_request

This hook allows modules to affect the request immediately after the request has been read, and before any other phases have been processes. This allows modules to make decisions based upon the input header fields

### (RUN_FIRST) ap_hook_quick_handler

Run the quick handler functions for each module. The quick_handler is run before any other requests hooks are called (location_walk, directory_walk, access checking, et. al.). This hook was added to provide a quick way to serve content from a URI keyed cache.

### (RUN_FIRST) ap_hook_translate_name

This hook allow modules an opportunity to translate the URI into an actual filename.

### (RUN_FIRST) ap_hook_map_to_storage

This hook allow modules to set the per_dir_config based on their own context (such as "<Proxy>" sections) and responds to contextless requests such as TRACE that need no security or filesystem mapping.

### (RUN_ALL) ap_hook_access_checker

This hook is used to apply additional access control to this resource. It runs *before* a user is authenticated, so this hook is really to apply additional restrictions independent of a user. It also runs independent of 'Require' directive usage.

### (RUN_FIRST) ap_hook_check_user_id

This hook is used to analyze the request headers, authenticate the user, and set the user information in the request record (r->user and r->ap_auth_type). This hook is only run when Apache determines that authentication/authorization is required for this resource (as determined by the 'Require' directive). It runs after the access_checker hook, and before the auth_checker hook.

### (RUN_FIRST) ap_hook_auth_checker

This hook is used to check to see if the resource being requested is available for the authenticated user (r->user and r->ap_auth_type). It runs after the access_checker and check_user_id hooks. Note that it will *only* be called if Apache determines that access control has been applied to this resource (through a 'Require' directive)

### (RUN_ALL) ap_hook_fixups

Allows modules to perform module-specific fixing of header fields.  This is invoked just before any content-handler

### (VOID) ap_hook_insert_filter

This hook allows modules to insert filters for the current request

### (RUN_ALL) ap_hook_log_transaction

This hook allows modules to perform any module-specific logging activities over and above the normal server things.