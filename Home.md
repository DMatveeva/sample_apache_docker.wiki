This project covers static web site on Apache Web Server running in docker container.

1) Create project with the following structure:

/sample_apache_docker
<br/>&emsp;Dockerfile
<br/>&emsp;/website_apache
<br/>&emsp;&emsp;index.html

We are going to create our image from official image of Apache HTTP Server.
Dockerfile:

`FROM httpd:2.4`

Our web page index.html:

`<head>`
<br/>&emsp;`<title>Test website</title>`
<br/>`</head>`
<br/>`<body>`
<br/>&emsp;`<h1> Static site on Apache Web Service</h1>`
<br/>`</body>`


2) Create docker image.

`sudo docker image -t apache2 .`

3) Run docker container with name aw. 

`sudo docker run -dit --name aw -v $PWD/website_apache:/usr/local/apache2/htdocs/ -p 8080:80 apache2`

The -v option mounts as a volume directory `/website_apache` on our docker host to the `/usr/local/apache2/htdocs/` in docker container. It's a directory from which apache is loading its html pages by default.

4) Visit `localhost:8080` and check the site is working.