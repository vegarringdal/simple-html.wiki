Using a starter kit is a easy way to get started, but its useful to understand a little how it works. I assume you know how npm modules & package.json works, so I will not go into any details about this. The project have 2 commands you can run.

* `npm start`
  * This runs app in development mode and launches local web server at localhost port 4444
* `npm run build`
  * This generates a production build, when its done you will find the files under `build` folder.

Atm please overlook everything in the root folder except `src` folder. This will have will have all the source to our web page. Under `src` folder you will find 4 files.

* `index.css`
  * This loads tailwindcss and basic style for body
* `index.html`
  * Simple standard html file, only part worth noticing here is the `$css`,`$bundles` in header and `<app-root></app-root>` in body.
    * `$css` is just here to tell fusebox bundler to inject the css here
    * `$bundles` is just here to tell fusebox bundler to inject path to javascript here
    * `<app-root></app-root>` is the root of our web app. All elements we generate will be inside here.
* `index.ts`
  * This is the first code thats loaded by index.html, you dont need to change this. All it does is load index.css file. And load a helper library `custom-elements-hmr-polyfill` to make web development more fun when we do edits. And load load our app-root element & resets our app-root on saves.
* `app-root.ts`
  * This contains our main root element. From this element we will add the rest of the application.