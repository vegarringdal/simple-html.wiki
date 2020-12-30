Makes it easy to update/listen for changes to property set locally or externaly

```ts
@property(options: { skipRender: boolean })
```

```ts
@customElement('app-root')
class Ele extends HTMLElement {
    @property() myProp = "X"


    valuesChangedCallback(type: 'property'|'attribute', name: string, oldValue: string, newValue: string) {
        // do something 
        console.log(arguments)
    }
    

    render() {
        return this.myProp;
    }
}
```