# Project Structure

## MVC
* we want to use MVC structure (connecting to DB in progress)
* M(Model)
  * currently using json files to store graph data, working on mongoDB now
  * more details on [Model](databases)
* V(View)
  * front-end using echarts, bootstrap, font-awesome to present graphs and other GUI
  * more details on [View](front end)
* C(Controller)
  * back-end using flask and networkx, allowing users to register/login, download raw data, edit graphs, etc. 
  * more details on [Controller](back end)

## Basic Workflow
* the following image shows the workflow behind the browser:
![mathkg-workflow](https://user-images.githubusercontent.com/30679848/63085990-753b0780-bf81-11e9-96f0-ba9cf4e72c45.png)