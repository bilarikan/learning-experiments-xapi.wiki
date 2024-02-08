In this wiki you'll find the learning experiments I've used to further my expertise with xAPI.


**Goal**  
In this xAPI Learning Experiment my aim is to create a small test tech-stack that can help in practicing the crafting, transmission, and receipt confirmation of an xAPI statement from a plain webpage to an LRS.
> **Outcome**  
> The experiment failed at the end, as I was not able to confirm transmission of the xAPI statement to the LRS.  
> Though, I did improve my knowledge of the xAPI pipeline, and have a nearly complete xAPI statement transmission tech-stack.  
>  
> **Next experiment**  
> I'll need to take a closer look and learn more about each of the parts involved in the xAPI statement's transmission (script, execution, json transmission, receipt).  
> I'll need to improve my front-end development knowledge of how the Astro framework islands and builds work, to know how to best include the script on the built page. Or change over to a simpler basic page to reduce the additional learning required.

# Reading List
**Astro** The web framework for content driven sites
* Home page [link](https://astro.build/)
* Documentation [link](https://docs.astro.build/en/getting-started/)
* Astro prerequisites [link](https://docs.astro.build/en/install/auto/)
* Starlight theme for Astro [link](https://github.com/withastro/starlight/tree/main/examples/basics)
* Build an Astro site with Docker [link](https://docs.astro.build/en/recipes/docker/)

**xAPI**
* xAPI.js Communicate over xAPI using JavaScript [link](https://www.xapijs.dev/)
* TinCanJS JavaScript library for xAPI [link](https://rusticisoftware.github.io/TinCanJS/)
* XAPI.com Helping you understand and implement xAPI [link](https://xapi.com/)
* ADL xAPI Experience API (xAPI) Standard [link](https://adlnet.gov/projects/xapi/
* xAPI 2.0 specification, documentation, and source code [link](https://opensource.ieee.org/xapi/about)
* Large list of xAPI resources by Jason Haag [link](https://veracity.it/xapi_developer_ultimate_resource_list) 

**Docker** Provides the ability to package and run an application in a loosely isolated environment called a container
* Documentation [link](https://docs.docker.com/get-docker/)

**SQL LRS** A Learning Record Store (LRS) is a persistent store for xAPI statements and associated attachments and documents
* Github [link](https://github.com/yetanalytics/lrsql)
* Overview [link](https://github.com/yetanalytics/lrsql/blob/main/doc/overview.md)
* Docker image [link](https://github.com/yetanalytics/lrsql/blob/main/doc/docker.md)
* Configuration Variables [link](https://github.com/yetanalytics/lrsql/blob/main/doc/env_vars.md)

**xAPI Specification** 
* Github [link](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md#datatransfer)

# Experiment 1
In this experiment I'll aim to locally host a simple static site, locally host an LRS, implement the transmission of an xAPI statement to one of the static site button selections, and confirm the xAPI statement is sent to the LRS.  
**Need to have** 
* Node.js - v18.14.1 or higher.
* Text editor such as VSCode.
* Know how to use the Terminal, as Astro is accessed through its command-line. interface (CLI).
* Docker installed on your local machine. 

## Build the site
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
* Build the container by running the following command in your project’s root directory.
```
docker build -t <your-astro-image-name> .
```
This will output an image, which you can run locally or deploy to any platform. I went with `docker build -t astro-starlight-documentation-site .`  

* Run the image as a local container, with the following command
```
docker run -p <local-port>:<container-port> <your-astro-image-name>
```
* Replace `<local-port>` with an open port on your machine. Replace `<container-port>` with the port exposed by your Docker container (`8080` in the above examples.). I went with `docker run -p 4321:8080 astro-starlight-documentation-site .` 

* You should be able to access the site at `http://localhost:<local-port>`. I my case `http://localhost:4321`.

## Run a temporary SQL LRS Container
> Feel free to do this steps after implementing the xAPI statement, I originally planned to build and run an insecure SQL LRS container. I later had a few challenges with the certificates and security configurations. Rather than take the time to set everything up for this experiment, I decided to go with this temporary running container approach.
* Temporarily run SQL LRS directly from the Docker CLI in its default SQLite configuration and insecure options
```
docker run \
    -it \
    -p 8080:8080 \
    -e LRSQL_API_KEY_DEFAULT=my_key \
    -e LRSQL_API_SECRET_DEFAULT=my_secret \
    -e LRSQL_ADMIN_USER_DEFAULT=my_username \
    -e LRSQL_ADMIN_PASS_DEFAULT=my_password \
    -e LRSQL_DB_NAME=db/lrsql.sqlite.db \
    -v lrsql-db:/lrsql/db \
    yetanalytics/lrsql:latest
```
Note the `-it` option gives a pseudo-TTY and attaches to the container, allowing you to stop the SQL LRS container by interrupting the terminal with Ctrl+C. In production use, `-d` is preferable. 

* After the SQL LRS and a `Yet Analytics SQL LRS` logo is shown in the terminal, navigate to `http://localhost:8080/admin` or `http://localhost:8080/admin` to access the UI. Using the username and password set in the run command `my_username` and `my_password`.

## Implement the xAPI Statement 
I decided to create an external script file that will be included in the index.mdx file of the Astro project, and be included in the index.html file after building the project. **Hopefully**.
* Create a script file in the `public` folder of the Astro project. I went with `xapiscript.js`
* Prepare the script that will transmit the xAPI statement, this will go into the script file just created
```
document.addEventListener('DOMContentLoaded', (event) => {
    const statement = {
        "actor": {
            "name": "John Doe",
            "mbox": "mailto:john.doe@example.com"
        },
        "verb": {
            "id": "http://adlnet.gov/expapi/verbs/attended",
            "display": {"en-US": "attended"}
        },
        "object": {
            "id": "http://exampledocs.com/your-page",
            "definition": {
                "name": {"en-US": "ExampleDocs Page"},
                "description": {"en-US": "A page visited by the user."}
            }
        }
    };

    // LRS endpoint
    const endpoint = 'http://localhost:8080/data/xAPI/statements';
    
    // Included for testing only
    const apiKey = 'my_key';
    const apiSecret = 'my_secret';

    const authHeader = 'Basic ' + btoa(`${apiKey}:${apiSecret}`);

    fetch(endpoint, {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'Authorization': authHeader,
            'X-Experience-API-Version': '1.0.3'
        },
        body: JSON.stringify(statement),
    })
    .then(response => {
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        return response.json();
    })
    .then(data => console.log('xAPI statement sent successfully:', data))
    .catch((error) => console.error('Error sending xAPI statement:', error));
});
```
* Link to the script file in the test page. 
```
---  
Front matter
---  

<script src="/xapiscript.js"></script>

Content
```
* I went with the index page, hoping to have the script run when the page is visited. So my index.mdx file looks like this:
```
---

title: Welcome to Starlight
description: Get started building your docs site with Starlight.
template: splash
hero:
  tagline: Congrats on setting up a new Starlight project!
  image:
    file: ../../assets/houston.webp
  actions:
    - text: Example Guide
      link: /guides/example/
      icon: right-arrow
      variant: primary
    - text: Read the Starlight docs
      link: https://starlight.astro.build
      icon: external
---

<script src="/xapiscript.js"></script>

import { Card, CardGrid } from '@astrojs/starlight/components';

## Next steps

<CardGrid stagger>
	<Card title="Update content" icon="pencil">
		Edit `src/content/docs/index.mdx` to see this page change.
	</Card>
	<Card title="Add new content" icon="add-document">
		Add Markdown or MDX files to `src/content/docs` to create new pages.
	</Card>
	<Card title="Configure your site" icon="setting">
		Edit your `sidebar` and other config in `astro.config.mjs`.
	</Card>
	<Card title="Read the docs" icon="open-book">
		Learn more in [the Starlight Docs](https://starlight.astro.build/).
	</Card>
</CardGrid>
```
* Change the temporary LRS docker run command by adding `-e LRSQL_ALLOW_ALL_ORIGINS=true \` to include an insecure workaround to avoid Cross-Origin Resource Sharing policy issues (CORS)
```
docker run \
    -it \
    -p 8080:8080 \
    -e LRSQL_API_KEY_DEFAULT=my_key \
    -e LRSQL_API_SECRET_DEFAULT=my_secret \
    -e LRSQL_ADMIN_USER_DEFAULT=my_username \
    -e LRSQL_ADMIN_PASS_DEFAULT=my_password \
    -e LRSQL_DB_NAME=db/lrsql.sqlite.db \
    -e LRSQL_ALLOW_ALL_ORIGINS=true \
    -v lrsql-db:/lrsql/db \
    yetanalytics/lrsql:latest
```
* Build and preview the test site

* 


## Test the xAPI statement transmission


