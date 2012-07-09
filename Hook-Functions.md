# Hook Functions

## Hook Functions

The hook functions which be implemented by mod_mruby is as follows. 

Hook Function      | Type     | Hook Ordering
-------------------|----------|--------------------------------------------
post_read_request  |RUN_ALL   |APR_HOOK_FIRST,APR_HOOK_MIDDLE,APR_HOOK_LAST
quick_handler      |RUN_FIRST |APR_HOOK_FIRST,APR_HOOK_MIDDLE,APR_HOOK_LAST
translate_name     |RUN_FIRST |APR_HOOK_FIRST,APR_HOOK_MIDDLE,APR_HOOK_LAST
map_to_storage     |RUN_FIRST |APR_HOOK_FIRST,APR_HOOK_MIDDLE,APR_HOOK_LAST
access_checker     |RUN_ALL   |APR_HOOK_FIRST,APR_HOOK_MIDDLE,APR_HOOK_LAST
check_user_id      |RUN_FIRST |APR_HOOK_FIRST,APR_HOOK_MIDDLE,APR_HOOK_LAST
auth_checker       |RUN_FIRST |APR_HOOK_FIRST,APR_HOOK_MIDDLE,APR_HOOK_LAST
fixups             |RUN_ALL   |APR_HOOK_FIRST,APR_HOOK_MIDDLE,APR_HOOK_LAST
insert_filter      |VOID      |APR_HOOK_FIRST,APR_HOOK_MIDDLE,APR_HOOK_LAST
handler            |RUN_FIRST |APR_HOOK_REALLY_FIRST
log_transaction    |RUN_ALL   |APR_HOOK_FIRST,APR_HOOK_MIDDLE,APR_HOOK_LAST

### About VOID, RUN_ALL and RUN_FIRST
* VOID ・・・ Implement a hook that has no return code, and therefore runs all of the registered functions.

* RUN_ALL ・・・ Implement a hook that runs until one of the functions returns something other than OK or DECLINE.

* RUN_FIRST ・・・  Implement a hook that runs until the first function returns something other than the value of decline.

### Hook Ordering

* APR_HOOK_REALLY_FIRST ・・・ run this hook first, before ANYTHING

* APR_HOOK_FIRST ・・・ run this hook first

* APR_HOOK_MIDDLE ・・・ run this hook somewhere

* APR_HOOK_LAST ・・・ run this hook after every other hook which is defined

* APR_HOOK_REALLY_LAST ・・・ run this hook last, after EVERYTHING

## Explanation

### post_read_request

This hook allows modules to affect the request immediately after the request has been read, and before any other phases have been processes. This allows modules to make decisions based upon the input header fields

### quick_handler

Run the quick handler functions for each module. The quick_handler is run before any other requests hooks are called (location_walk, directory_walk, access checking, et. al.). This hook was added to provide a quick way to serve content from a URI keyed cache.

### translate_name

This hook allow modules an opportunity to translate the URI into an actual filename.

### map_to_storage

This hook allow modules to set the per_dir_config based on their own context (such as "<Proxy>" sections) and responds to contextless requests such as TRACE that need no security or filesystem mapping.

### access_checker

This hook is used to apply additional access control to this resource. It runs *before* a user is authenticated, so this hook is really to apply additional restrictions independent of a user. It also runs independent of 'Require' directive usage.

### check_user_id

This hook is used to analyze the request headers, authenticate the user, and set the user information in the request record (r->user and r->ap_auth_type). This hook is only run when Apache determines that authentication/authorization is required for this resource (as determined by the 'Require' directive). It runs after the access_checker hook, and before the auth_checker hook.

### auth_checker

This hook is used to check to see if the resource being requested is available for the authenticated user (r->user and r->ap_auth_type). It runs after the access_checker and check_user_id hooks. Note that it will *only* be called if Apache determines that access control has been applied to this resource (through a 'Require' directive)

### fixups

Allows modules to perform module-specific fixing of header fields.  This is invoked just before any content-handler

### insert_filter

This hook allows modules to insert filters for the current request

### log_transaction

This hook allows modules to perform any module-specific logging activities over and above the normal server things.


