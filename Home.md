In the learning-experiments-xapi wiki, you will find the research, readings, and notes used in the experiments I've used to learn about xAPI.

# Reading List
**Astro** The web framework for content driven sites
* Home page [link](https://astro.build/)
* Documentation [link](https://docs.astro.build/en/getting-started/)
* Astro prerequisites [link](https://docs.astro.build/en/install/auto/)
* Starlight theme for Astro [link](https://github.com/withastro/starlight/tree/main/examples/basics)
* Build an Astro site with Docker [link](https://docs.astro.build/en/recipes/docker/)

**xAPI.js** Communicate over xAPI using JavaScript
* Documentation [link](https://www.xapijs.dev/)

**TinCanJS** JavaScript library for the Experience API (xAPI) (aka Tin Can API)
* Documentation [link](https://rusticisoftware.github.io/TinCanJS/)

**XAPI.com** Dedicated to helping you understand and implement xAPI (Experience API) 
* Home page [link](https://xapi.com/)

**Docker** Provides the ability to package and run an application in a loosely isolated environment called a container
* Documentation [link](https://docs.docker.com/get-docker/)

# Experiment 1
**Need to have** 
* Node.js - v18.14.1 or higher.
* Text editor such as VSCode.
* Know how to use the Terminal, as Astro is accessed through its command-line. interface (CLI).
* Docker installed on your local machine. 

## Build the site
In this experiment I'll aim to locally host a simple static site, locally host an LRS, implement the transmission of an xAPI statement to one of the static site button selections, and confirm the xAPI statement is sent to the LRS.

* Open the terminal from the folder where the project will be stored, and run the following command to create a Astro project using the starlight theme. 
```
npm create astro@latest -- --template starlight
```
  * When asked where should the project be created enter only `.` as the terminal was already started from the project folder. 
  * Run the Node Package Manager command `npm run dev` to launch the dev server and view the downloaded project from the URL the command will provide.
```
npm run dev
```

> **Questions I have at the moment**  
> - [x] The Astro theme seems to only work with Markdown .md and .mdx files and syntax to display the webpages.  
> Need to build the project with `npm run build`
> - [ ] How to send a statement from the Astro Starlight theme using javascript
> - [ ] Figure out if javascript will be the only way to send the json (xapi statement)

* Running the command `npm run build` will build the production site to ./dist/ with full html and Javascript
```
npm run build
```
* Running the command `npm run preview` will let you preview the build locally
```
npm run preview
```
## Build an NGINX Site Container 
* Create a file called `Dockerfile` in the project’s root directory, with the following:
```
FROM node:lts AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine AS runtime
COPY ./nginx/nginx.conf /etc/nginx/nginx.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
```
* Add a '.dockerignore' file in project root to describe which files or folders should be ignored in the Docker `COPY` or `ADD` commands.
```
.DS_Store
node_modules
dist
```
* Create a folder called `nginx` in the project’s root directory and create a file called `nginx.conf` inside, with the following
```
worker_processes  1;

events {
  worker_connections  1024;
}

http {
  server {
    listen 8080;
    server_name   _;

    root   /usr/share/nginx/html;
    index  index.html index.htm;
    include /etc/nginx/mime.types;

    gzip on;
    gzip_min_length 1000;
    gzip_proxied expired no-cache no-store private auth;
    gzip_types text/plain text/css application/json application/javascript application/x-javascript text/xml application/xml application/xml+rss text/javascript;

    error_page 404 /404.html;
    location = /404.html {
            root /usr/share/nginx/html;
            internal;
    }

    location / {
            try_files $uri $uri/index.html =404;
    }
  }
}
```
* Build your container by running the following command in your project’s root directory.
```
docker build -t <your-astro-image-name> .
```
This will output an image, which you can run locally or deploy to any platform. I went with `docker build -t astro-starlight-documentation-site .`  

* Run the image local container, with the following command
```
docker run -p <local-port>:<container-port> <your-astro-image-name>
```
* Replace `<local-port>` with an open port on your machine. Replace `<container-port>` with the port exposed by your Docker container (`8080` in the above examples.). I went with `docker run -p 4321:8080 astro-starlight-documentation-site .` 

* You should be able to access the site at `http://localhost:<local-port>`. I my case `http://localhost:4321`.

## Build the LRS Container


## Implement the xAPI Statement 


## Update the site and container


## Test the xAPI statement transmission

