Now we will have a closer look at the starting point of our application, the `app-root.ts`.

Your `app-root.ts` should look something like this:

```ts
import { html } from "lit-html";
import { customElement } from "@simple-html/core";

@customElement("app-root")
export default class extends HTMLElement {
  public render() {
    return html`
      <span class="inline-block p-2 m-2 bg-indigo-500 text-white">hello world</span> `;
  }
}
```

Here is the same, but Ive added some comments. Look in the links under for more details about the subject.

```ts
// first 2 lines just import html and customElement functions we need.
import { html } from "lit-html";
import { customElement } from "@simple-html/core";

// With the customElement function we define our html element, we use this as a decorator, this is why we have a `@` before it.
// Decorators are like a wrapper function that can add/alter how class/functions behaves.
// Simple-html decorator makes a base class and use your class to extend it.
// This way it can catch standard native callbacks before you and act on them
@customElement("app-root")
export default class extends HTMLElement {

  // Every element have a lifecycle, we will get into this later.
  // Render function is always called when element is connected first time, or when you call it manually.
  // Here you will mostly return a template result using lit-html its tagged template "html"
  public render() {
    return html`
      <span class="inline-block p-2 m-2 bg-indigo-500 text-white">hello world</span> `;
  }
}
```
* see here for more info about [tagged template](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#Tagged_templates)
* see here for more info about [lit-html](https://lit-html.polymer-project.org/)
* see here for more info about [decorators](https://www.typescriptlang.org/docs/handbook/decorators.html)
