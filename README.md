# Waline Server deploy on vercel

This directory is a brief example of a [Waline](https://waline.js.org/) app that can be deployed with Vercel and zero configuration.

## Deploy Your Own

Deploy your own Waline project with Vercel.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/import/project?template=https://github.com/AnyFork/waline-server-vercel/tree/master/)

### How We Created This Example

Serverless Function path: `api/index.js`

```
const Application = require('@waline/vercel');

module.exports = Application({
    plugins: [],
    async postSave(comment) {
        // do what ever you want after comment saved
    },
});
```
Vercel configuration file (vercel.json)
```
{
    "$schema": "https://openapi.vercel.sh/vercel.json",
    // Build optimization: Accelerate dependency installation, domestic mirror
    "installCommand": "npm install --registry=https://registry.npmmirror.com",
    "functions": {
        "api/index.js": {
            //Increase the memory to 2048 (default is 1GB, maximum limit for the free version is 2048)
            "memory": 2048,
            //The maximum running time of the free version of serverless is 10 seconds; please use it reasonably.
            "maxDuration": 10,
            //The runtime depends on @vercel/node, and the version needs to be specified explicitly; it cannot be specified as @5.x.
            "runtime": "@vercel/node@5.6.15",
            //Deploy to Hong Kong/Singapore nodes for faster access from within China. The free version only allows inputting one region.
            "regions": ["hkg1"]
        }
    },
    "routes": [
        //Configure the site's favicon.ico
        {
            "src": "/favicon.ico",
            "dest": "/public/favicon.ico"
        },
        //Configure robots.txt mapping routes
        {
            "src": "/robots.txt",
            "dest": "/public/robots.txt",
            "headers": {
                "Cache-Control": "no-cache, no-store, must-revalidate",
                "Pragma": "no-cache",
                "Expires": "0"
            }
        },
        //Static resource CDN caching (long-term caching to reduce the number of requests)
        {
            "src": "/(css|js|img|fonts)/.*",
            "dest": "/public/$1/$0",
            "headers": {
                //1-year cache
                "Cache-Control": "public, max-age=31536000, immutable",
                //It is recommended to replace it with your actual domain name to enhance security.
                "Access-Control-Allow-Origin": "*"
            }
        },
        //Interface routing (priority forwarding to API functions)
        {
            "src": "/(.*)",
            "dest": "api/index.js",
            "headers": {
                //It is recommended to replace it with your actual domain name to enhance security.
                "Access-Control-Allow-Origin": "*",
                "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE, OPTIONS",
                "Access-Control-Allow-Headers": "Content-Type, Authorization"
            }
        }
    ]
}
```
Note: When deploying for the first time via a GitHub repository, you may encounter the error "This Serverless Function has crashed". After connecting to the Neon database and redeploying, it will work successfully.

### Deploying From Your Terminal

You can deploy your new Waline project with a single command from your terminal using [Vercel CLI](https://vercel.com/download):

```shell
vercel
```
