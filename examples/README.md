# Examples

```python
python wsgi.py #from the examples directory
```
python loads the web server in wsgi.py. 

Facade for the talkweb is gate.py, we import that in wsgi.py and 
we ask the wsgi to make the https server with gate.application.

This is not working yet.  

or


## Setup up with Apache httpd

## Edit the deploy script in examples directory, 
Set the appname as 'twexamples'

Goto the examples directory and
- chmod u+x ./deploy
- sudo ./deploy

## Mapping responders to the URL in routes file, 

What comes with the examples app in the routes (examples/app/) file are the following,
/simpleresponder simpleresponder
/ajax-get ajax-get
/ajax-json ajax-json
/ajax-post ajax-post
/file file
/getform getform
/mod/simpleresponder mod/simpleresponder
/postform postform
/requestheaders requestheaders
/session session
/urlqs urlqs

# Deploying to /usr/local/app and /usr/local/apache2/htdocs

Run ./deploy as root - it deploys to, 
/usr/local/app/<appname>
/usr/local/apache2/htdocs/<appname>

Configure gate.py as WSGIScriptAlias for the apache's httpd.conf,
```
WSGIScriptAlias /ex /usr/local/app/<appname>/gate.py
<Directory "/usr/local/<appname>/examples">
Require all granted
</Directory>
```

Use the browser to go to 
http://localhost/twexamples/simpleresponder
http://localhost/twexamples/ajax-get
http://localhost/twexamples/ajax-json
http://localhost/twexamples/ajax-post
http://localhost/twexamples/file file
http://localhost/twexamples/getform
http://localhost/twexamples/<module name>/simpleresponder 
http://localhost/twexamples/postform
http://localhost/twexamples/postform
http://localhost/twexamples/requestheaders
http://localhost/twexamples/session session
http://localhost/twexamples/urlqs urlqs
