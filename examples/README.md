# Examples

```python
python wsgi.py #from the examples d
```
python loads the web server in wsgi.py. 

Facade for the talkweb is gate.py, we import that in wsgi.py and 
we ask the wsgi to make the https server with gate.application

This is not working yet. 

or


## Setup up with Apache

Edit the deploy script in examples directory, 
Set the appname as twexamples

Goto the examples directory and
- chmod u+x ./deploy
- sudo ./deploy

Run ./deploy which deploys to, 
/usr/local/app/<appname>
/usr/local/apache2/<appname>

Configure gate.py as WSGIScriptAlias for the apache's httpd.conf,
```
WSGIScriptAlias /ex /usr/local/app/<appname>/gate.py
<Directory "/usr/local/<appname>/examples">
Require all granted
</Directory>
```

Use the browser to go to https://localhost/twexamples/simpleresponder
