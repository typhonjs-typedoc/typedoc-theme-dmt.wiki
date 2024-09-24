The "default modern theme" (DMT) requires generated docs to be served by a web server. This is due to the DMT using `ES Modules` loading which [requires
a web server](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules#troubleshooting). When trying to open a page with a `file://` URL you will receive a CORS error. There are several easy options described below on how you can serve docs or access them locally through an IDE web server and / or how to easily start your own web server to view docs locally:

---

- Github Pages is very easy to setup to serve `docs` and the `setup` section for `Pages` looks like this:
![github-pages](https://github.com/user-attachments/assets/3bee4dc7-eedb-46d3-a076-ffe7b042325c)

---

- IDEs like WebStorm / VSCode have automatic web servers to open docs directly from the IDE. You might need the [LiveServer](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) plugin for VSCode. I use WebStorm and the docs will just open from the IDE and work out of the box.

---

- There are plenty of various server packages for Node available on NPM. The static page server that I find easiest to use is [sirv](https://www.npmjs.com/package/sirv), but [sirv-cli](https://www.npmjs.com/package/sirv-cli) makes it easy. You can use [npx](https://docs.npmjs.com/cli/v8/commands/npx) to invoke `sirv-cli` and create the following NPM script to serve the generated docs assuming they are in a `docs` folder. You can then open the docs from your browser to the local static web server.

```json
{
  "scripts": {
    "sirv": "npx sirv-cli docs --host"
  }
}
```