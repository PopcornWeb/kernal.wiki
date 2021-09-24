# version
`k.version`
Returns the version of kernal.
# Rendering
## Normal Render
A normal render (`k.render()`) will completely replace the contents of body.
## Safe Render
A safe render (`k.safe_render()`) will add to body, so any existing code will remain.
# Views
## Creating A View
A view can be created with HTML.
```js
let navbar = new k.View("<nav></nav>")
```
## Adding A View To The Page
A view can be added to the page with `k.add_view(view)`
It won't be rendered until you run `k.render()` or `k.safe_render()`
# Components
A component has arguments, and they can be specified.
```js
card = new k.Component(new k.View('<div class="card">{content}</div>'))
introduction = card.k({"content":"Hello, world!"}) // a view, that can be rendered
```
