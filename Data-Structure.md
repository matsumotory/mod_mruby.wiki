# Data Structure

## request_rec

The request_rec is stored a userdata.
It has a table which lets you do useful things with it.

The member of the request_rec which be used by mod_mruby is as follows. 

Member             | Type    | writable
-------------------|---------|---------
the_request        | String  | yes
protocol           | String  | yes
vlist_validator    | String  | yes
user               | String  | yes
ap_auth_type       | String  | yes
unparsed_uri       | String  | yes
uri                | String  | yes
filename           | String  | yes
canonical_filename | String  | yes
path_info          | String  | yes
args               | String  | yes
hostname           | String  | yes
status_line        | String  | yes
range              | String  | yes
content_type       | String  | yes
handler            | String  | yes
content_encoding   | String  | yes
assbackwards       | Integer | no
proxyreq           | Integer | no
header_only        | Integer | no
proto_num          | Integer | no
status             | Integer | no
method_number      | Integer | no
chunked            | Integer | no
read_body          | Integer | no
read_chunked       | Integer | no
used_path_info     | Integer | no
eos_sent           | Integer | no
no_cache           | Integer | no
no_local_copy      | Integer | no

## server_rec

The server_rec is stored various bits of information about the server and its operations. 

The member of the request_rec which be used by mod_mruby is as follows.

Member             | Type    | writable
-------------------|---------|---------
error_fname        | String  | yes
document_root      | String  | no
loglevel           | Integer | yes
