In the learning-experiments-xapi wiki, you will find the research, readings, and notes used in the experiments I've used to learn about xAPI.

# Reading List
**Astro** The web framework for content driven site
* Home page [link](https://astro.build/)
* Documentation [link](https://docs.astro.build/en/getting-started/)
* Astro prerequisites [link](https://docs.astro.build/en/install/auto/)
* Starlight theme for Astro [link](https://github.com/withastro/starlight/tree/main/examples/basics)
* Build an Astro site with Docker [link](https://docs.astro.build/en/recipes/docker/)

**xAPI.js** Communicate over xAPI using JavaScript.
* Documentation [link](https://www.xapijs.dev/)

**TinCanJS** JavaScript library for the Experience API (xAPI) (aka Tin Can API)
* Documentation [link](https://rusticisoftware.github.io/TinCanJS/)

**XAPI.com**
* Site dedicated to helping you understand and implement xAPI (Experience API) [link](https://xapi.com/)


# Experiment 1
**Need to have** 
* Node.js - v18.14.1 or higher.
* Text editor such as VSCode.
* Know how to use the Terminal, as Astro is accessed through its command-line. interface (CLI).
* Docker installed on your local machine. 

## Build the site
In this experiment I'll aim to locally host a simple static site, locally host an LRS, implement the transmission of an xAPI statement to one of the static site button selections, and confirm the xAPI statement is sent to the LRS.

* Open the terminal from the folder where the project will be stored, and run the following command to create a Astro project using the starlight theme. 
`npm create astro@latest -- --template starlight`
  * When asked where should the project be created enter only `.` as the terminal was already started from the project folder. 
  * Run the Node Package Manager command `npm run dev` to launch the dev server and view the downloaded project from the URL the command will provide.

> **Questions I have at the moment**  
> - [x] The Astro theme seems to only work with Markdown .md and .mdx files and syntax to display the webpages.  
> Need to build the project with `npm run build`
> - [ ] How to send a statement from the Astro Starlight theme using javascript
> - [ ] Figure out if javascript will be the only way to send the json (xapi statement)

* Running the command `npm run build` will build the production site to ./dist/ with full html and Javascript
* Running the command `npm run preview` will let you preview the build locally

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

## Build the LRS Container


## Implement the xAPI Statement 


## Update the site and container


## Test the xAPI statement transmission

