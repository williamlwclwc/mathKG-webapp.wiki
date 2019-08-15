# Deployment

## gunicorn
* tutorial: [flask + gunicorn tutorial](https://spacewander.github.io/explore-flask-zh/13-deployment.html)
* run production server:
1. Make sure you have your virtual environment activated
2. Install dependencies into your virtual environment
3. Run server in background: $ gunicorn math-server:app -p math-server.pid -b 10.110.165.244:5000 -D
4. See the pid of your server: $ cat math-server.pid
5. Shutdown your server: $ kill "pid of your server"

## nginx
* reverse proxy
* load balancer
* do not need this at this moment