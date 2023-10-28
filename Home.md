## AI-DEV-PROJECT
### In a nutshell

> Title is work in progress. 

Project is about connecting AI with SEO, which checks websites, identifies issues e.g. `missing meta description` and generates content based on, content on the website and  best practices for SEO.

## Tech Stack
### <img src='https://d1muf25xaso8hp.cloudfront.net/https%3A%2F%2Fmeta-l.cdn.bubble.io%2Ff1678214001507x239515035225292830%2F1_ti5CnGh_T4Kqy5aCTLJRcg.png?w=50&h=50'> F-KIT Stack <img src='https://learn.svelte.dev/favicon.png' height='50'>  

Project is a full stack web application build popular, fast, developer-friendly and tested web technologies.

The core of out stack is **Svetltekit** for both front-end and server side of the application, **TailwindCSS** for styling, and **Firebase** as database and authentication service. 

Project is currently hosted on **onrender**, which should be reconsidered moving forward and for production.

- #### [SvelteKit](https://kit.svelte.dev/)
- #### [Firebase(firestore)](https://firebase.google.com/products/firestore)
- #### [Tailwind CSS](https://tailwindcss.com/)
- #### [onrender.com](https://onrender.com)


> Since Svelte <img src='https://learn.svelte.dev/favicon.png' height='20'> is relatively new javascript framework I highly recommend going through the **[tutorial](https://learn.svelte.dev/tutorial/welcome-to-svelte)** to grasp the basics of the framework.


## Design
All of our designs have been created in Figma by [Natalia](https://github.com/itisnatalie). For further access, please contact her.

## Front End
Thanks to sveltekit the web application feels like native / single page application (SPA)🛀. 
For styling **TailwindCSS** was our first choice, since it is the best 🎉. We have not utilized and additional libraries yet, except icons.


> #### Icons
> I have used flowbite-svelte icons from the beginning, however, this will change, since more suitable libraries exist.
> For the future [iconify](https://iconify.design/getting-started/) will be implemented.


## Back-end
Again Thanks to sveltekit, all our server code lives in one codebase. Backend is written completely in javascript. 
We have utilized [Crawlee](https://crawlee.dev) for crawling.

## Workflow

1. Project in Notion is the main point, where we have assigned '*tickets*' 🎫 each sprint. 
2. For each feature in Notion a new branch on git in created.
3. After finishing the feature, branch is pushed to github and pull-request is created. 
4. Work is evaluated on **Coding Tuesdays 💻** and pull-requests are merged
5. Deploy process on onRender is triggered

Workflow is currently **not** automated, except onRender deploy process.

Please refer to our [Getting Started](https://github.com/impeterk/ai-dev-project/wiki/Getting-started) guide and follow the instructions, to start.

## Testing

Have to be implemented. However [vitest](https://vitest.dev/) looks promising.

## Roadmap

> Work in progress