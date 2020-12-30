Replace the code you have in `app-root.ts` with the code under and save file.
The webpage will now update with 2 buttons on the page, and our hello world box have been replaced by a bigger box with the current count
Sample shows under how we call a method on the class to update local class property and call render to update the page.
In the render function I have added a few classes to class attribute in `section, span, button`. This is classes from [tailwindcss](https://tailwindcss.com/) project. tailwind makes it easier and a lot more fun to style our html.

```ts
import { html } from "lit-html";
import { customElement } from "@simple-html/core";

@customElement("app-root")
export default class extends HTMLElement {
  // our counter
  public count = 0;
 
 
  // called when we click add button
  public addClick() {
    this.count++;
    this.render();
  }
  
  // called when we click subract button
  public subtractClick() {
    this.count--;
    this.render();
  }
 
  // click listeners are added when we use `@click` in lit-html, read more about this in lit-html docs
  public render() {
    return html`
      <section class="flex flex-col">
        <span class="inline-block p-2 m-2 bg-indigo-500 text-white text-center">
          current count
          <br />
          ${this.count}
        </span>
        <button class="p-2 m-2 bg-green-500" @click=${this.addClick}>
          add
        </button>
        <button class="p-2 m-2 bg-red-500" @click=${this.subtractClick}>
          subtract
        </button>
      </section>
    `;
  }
}
```

<details>
<summary>Do I always need to create class methods?</summary>
 
You could have also used arrow function instead of class method

```ts
 <button
  class="p-2 m-2 bg-red-500"
  @click=${() => {
    this.count++;
    this.render();
  }}>
  subtract
</button>
```

</details>