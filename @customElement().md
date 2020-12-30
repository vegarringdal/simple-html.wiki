This decorator helps you register the custom element/component.

```
import { html } from "lit-html";
import { customElement } from "@simple-html/core";

@customElement("app-root")
export default class extends HTMLElement {
 
  public render() {
    return html`
          hello world
    `;
  }
}
```

To use this you would now add `<app-root></app-root>` to you html


## Custom element methods

This is the built in methods simple-html component/element will have.

```ts
constructor(...result: any[]):void
```
* standard web component callback


```ts
connectedCallback(...result: any[]):void
```
* standard web component callback

```ts
render(...result: any[]):TemplateResult | Promise<TemplateResult>
```
* called when it want to render, you supply it with the lit-html template result here

```ts
updatedCallback():void
```
* called when render have updated


```ts
disconnectedCallback(...result: any[]):void
```
* standard web component callback

```ts
attributeChangedCallback(name: string, oldValue: string, newValue: string):void
```
* standard web component callback


```ts
valuesChangedCallback(type: 'property'| 'attribute', name: string, oldValue: string, newValue: string):void
```
* called when attributes or properties observed is updated


```ts
adoptedCallback(...result: any[]):void
```
* standard web component callback


```ts
registerDisconnectCallback(call: () => void):void
```
* helper function to get called back when its about to disconnect, useful if you have another component that needs to do something when you component disconnects

```ts
registerUpdatedCallback(call: () => void):void
```
* helper function like registerDisconnectCallback, this will only be called once, you need to reregister if you want update again
