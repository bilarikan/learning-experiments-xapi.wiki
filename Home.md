In the learning-experiments-xapi wiki, you will find the research, readings, and notes used in the experiments I've used to learn about xAPI.

# Tools and Frameworks used
## Astro Static Site Generator [link](https://astro.build/)
* Documentation [link](https://docs.astro.build/en/getting-started/)
* Astro prerequisites [link](https://docs.astro.build/en/install/auto/)
* Starlight theme for Astro [link](https://github.com/withastro/starlight/tree/main/examples/basics)

# Install Astro with it's Automatic CLI
* Need to have Node.js - v18.14.1 or higher, text editor such as VSCode, can use the Terminal as Astro is accessed through its command-line. interface (CLI).
* Open the terminal from the folder where the project will be stored, and run the following command to create a Astro project using the starlight theme. 
`npm create astro@latest -- --template starlight`
* * When asked where should the project be created enter only `.` as the terminal was already started from the project folder. 
* * Run the Node Package Manager command `npm run dev` to launch the dev server and view the downloaded project from the URL the command will provide.

## Questions I'll to answer
-[  ] How to send a statement from the Astro Starlight theme using javascript
-[  ] Figure out if javascript will be the only way to send the json (xapi statement)
It seems to only work with Markdown .md and .mdx files and syntax to display the webpages. 

* * Running the command `npm run build` will build the production site to ./dist/ with full html and Javascript
* * Running the command `npm run preview` will let you preview the build locally


