# Use Case

- [Output Filter](https://github.com/matsumoto-r/mod_mruby/wiki/Use-Case#wiki-output-filter)
- [Markdown Web Page](https://github.com/matsumoto-r/mod_mruby/wiki/Use-Case#wiki-markdown-web-page)

## Hello World
## Reverse Proxy
## Basic Auth
## Output Filter
``.md`` markdown file convert to html using output filter
##### httpd.conf
```apache
<FilesMatch "^.*\.md$">
    AddType text/html .md
    SetOutputFilter mruby
    mrubyOutputFilter /usr/local/apache/htdocs/filter.rb
</FilesMatch>
```
##### /path/to/filter.rb
```ruby
f = Apache::Filter.new

# Get response data
md_data = f.flatten
f.cleanup

# Setup markdown convert engine
css = "https://gist.github.com/andyferra/2554919/raw/2e66cabdafe1c9a7f354aa2ebf5bc38265e638e5/github.css"
title = "markdown"
md = Discount.new css, title

# Convert markdown document to html
html = md.md2html md_data

# Set response data
f.insert_tail html
f.insert_eos
```
##### test.md
```markdown
# Section
## aaa

- hoge
- foo

## bbb

__code__

    a = 1
    b = a + 1

```
##### curl
```html
$ curl http://127.0.0.1/test.md
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
<meta http-equiv="Content-Style-Type" content="text/css" />
<title>markdown</title>
<link rel="stylesheet" href="https://gist.github.com/andyferra/2554919/raw/2e66cabdafe1c9a7f354aa2ebf5bc38265e638e5/github.css" type="text/css" />
</head>
<body>
<a name="Section"></a>
<h1>Section</h1>

<a name="aaa"></a>
<h2>aaa</h2>

<ul>
<li>hoge</li>
<li>foo</li>
</ul>


<a name="bbb"></a>
<h2>bbb</h2>

<p><strong>code</strong></p>

<pre><code>a = 1
b = a + 1
</code></pre>
</body>
</html>
```
## Markdown Web Page
##### Activate mruby-discount when build mod_mruby
```ruby
  # use markdown on mod_mruby
  conf.gem :git => 'git://github.com/matsumoto-r/mruby-discount.git'
```
##### httpd.conf
```apache
<Location /mruby>
  AddHandler mruby-script .rb
</Location>
```
##### md.rb
```ruby
r = Apache::Request.new
r.content_type = "text/html"

# setup markdown engine
title = "md test"
css = "https://gist.github.com/andyferra/2554919/raw/2e66cabdafe1c9a7f354aa2ebf5bc38265e638e5/github.css"
md = Discount.new css, title

# create markdown data
body = <<DATA

# Section
## aaa

- hoge
- foo

## bbb

__code__

    a = 1
    b = a + 1

DATA

# create html
html = md.header
html << body.to_html
html << md.footer

# create reponse
Apache.echo html
```
##### Response (images)
Access to http://example.com/md.rb 
![response](https://dl.dropboxusercontent.com/s/fkzsuv94tr541zg/md_test.png)