This decorator help you listen for attribute changes and set this value to a property.
Atm only two options:
* `skipRender: boolean` setting this to false will prevent it from auto updateing if value is changed
* `attribute: string` so property and attibute does not need to be the same

```ts
@attribute(options: { skipRender?: boolean })
```

If you dont use decorator you need to use the native implementation `observedAttributes`
```ts
@customElement('app-root')
class Ele extends HTMLElement {
    static get observedAttributes() {
        return ['my-attribute'];
    }

    attributeChangedCallback(name: string, oldValue: string, newValue: string) {
        // do something and call render
    }

    valuesChangedCallback(type: 'property'|'attribute', name: string, oldValue: string, newValue: string) {
        // do something and call render
    }

    render() {
        return 'magic';
    }
}
```

If you use decorator same code can be written like this. 
Its splits camelcase `myAttribute` as `my-attribute`.