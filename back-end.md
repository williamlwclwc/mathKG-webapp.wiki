# Back-End:

## Dependencies and Virtual Environment
1. First you need to install python(3.5 or above) and python virtual environment and create your own virtural environment (e.g. venv) under the project folder by typing "$ python -m venv venv".
2. Activate virtual environment by: Open the project folder in terminal, type"$ source ./venv/bin/activate". You may also do this via Python Ides(e.g. pycharm) by configging the interpreter as venv and the python inside the folder.
3. If you activated your virtual environment successfully, your will see "(venv)" in your command line
4. Dependencies in a virtual environment can be exported: $ pip freeze > requirements.txt
5. Dependencies can be installed into a virtual environment: $ pip install -r requirements.txt
6. Deactivate virtual environment by: $ deactivate

## flask
* flask: a python server-end framework, official website: [flask website](https://flask.palletsprojects.com/en/1.1.x/)

* flask development server:
  1. Make sure you have your virtual environment activated
  2. Install dependencies into your virtual environment
  3. You can run server by typing:"$ python math-server.py" and open the link "http://127.0.0.1:5000/" in your browser
  4. Use "ctrl+c" to stop the server and use "$ deactivate" to quit virtual environment
* routing
    * make server do different things when users request different urls
    * http methods
    * web applications use different HTTP methods when accessing URLs.
    * by default, a route only answers to GET requests. You can use the methods argument of the route() decorator to handle different HTTP methods. use "if request.method == 'POST': " to distinguish get and post methods
* redirects
  * write with "return", redirect pages
  * add flash messages 
* render templates
  * write with "return", render html for users
* static files: 
  * dynamic web applications also need static files, that’s where the CSS and JavaScript files are coming from. 
  * our static folder includes data(stored graph data), rawdata(data without calculation of size and degree), backup data(graph data in previous versions), img(stored images), css, js
  * static files are cached by the browser, use ctrl + F5 to delete cache and refresh, or use file-path + ? + timestamp to force reloading
* template engine: 
  * jinja2, official websites: [jinja2 website](https://palletsprojects.com/p/jinja/)
  * htmls in flask can extends template htmls
  * can receive parameters transmitted from back-end server in htmls
* wtforms: 
  * provide easy ways to create forms in html
  * provide validation checks for each fields
  * provide submit fields which can make flask know which form to submit when there are multiple forms in a single web page
* tests: flask supports tests but not implemented at the moment

## networkx
* documents: [networkx docs](https://networkx.github.io/documentation/stable/index.html)
* can convert graph data between different formats, e.g. gexf, json, GraphML, GML, etc.
* provide tools to edit graph easily, i.e. add/edit/delete nodes/edges with lines of python code
* provide tools to analyze graphs, e.g. graph summary, nodes count, edges count, shortest paths, subgraphs, etc.