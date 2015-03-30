A flask-based web server that generates content based on discovered plug-ins and their documentation. Each plug-in provides accessibility via any browser and commenting for user feedback.

**Reference**

- http://glmatrix.net/docs/2.2.0/

### Implementation

A Flask application is running in a Gunicorn HTTP server and parses the results of `pyblish.api.discover()` in order to generate an index of plug-ins and their documentation along with commenting.

```python
# Psuedo-code
@app.route("/")
def home():
   for plugin in pyblish.api.discover():
      yield markdown.parse(plugin.doc)
```

Commenting is hosted and provided by [Disqus](https://disqus.com/).