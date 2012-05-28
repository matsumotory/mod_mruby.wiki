# Data Structure

## request_rec

The request_rec is stored a userdata.
It has a table which lets you do useful things with it.

The member of the request_rec which be used by mod_mruby is as follows. 

Member             | Type   | writable
:-----------------:|:------:|---------:
the_request        | String | yes
protocol           | String | yes
vlist_validator    | String | yes
user               | String | yes
ap_auth_type       | String | yes
unparsed_uri       | String | yes
uri                | String | yes
filename           | String | yes
canonical_filename | String | yes
path_info          | String | yes
args               | String | yes
hostname           | String | no
status_line        | String | no
range              | String | no
content_type       | String | no
handler            | String | no
content_encoding   | String | no
