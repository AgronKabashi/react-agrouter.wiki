RouteViews represents a view/content for a specific route segment.

When agrouter processes an uri it will generate an array with data from each segment. The data is filtered and out we get a new array with the results of those route segments that generated React components.

For instance, if the user navigates to `/about` the final result of that process could be:
```js
[HomeComponent, AboutComponent]
```
RouteViews can be nested and the depth determines what to render from the result above. 

Each RouteView component will extract its content from this array so the first one in the hierarchy will render the content from the first item in the array and the second one from the second and so on.
`Router` automatically adds one RouteView for you so HomeComponent would automatically be rendered, but for AboutComponent to be rendered we need another RouteView inside HomeComponent in order to continue the chain.

```jsx
const HomeComponent = () => {
  return <div>
    <nav>HEADER</nav>
    <RouteView>
      Default content
    </RouteView>
  </div>;
};

const AboutComponent = () => <div>About us</div>;
```


### Examples
```jsx
import { RouteView } from "react-agrouter";

// RouteViews are placeholder components.
// They will render route specific content returned
// from router actions or the default content inside of it
const HomeComponent = () => (
  <div>
    <h1>Home</h1>
    <RouteView>
      Default content for this component. Can be replaced with route specific content.
    </RouteView>
  </div>
);
```

```jsx
import { ROUTE_ACTION } from "react-agrouter";
export default {
  "/": {
    [ROUTE_ACTION]: () => <HomeComponent />,
    "detailed": () => <span>This will show inside a RouteView component if the parent has one</span>
  }
};

// Expected output for uri "/"
//  <div>
//    <h1>Home</h1>
//    <div>
//      Default content for this component. Can be replaced with route specific content.
//    </div>
//  </div>
//
// Expected output for uri "/detailed"
//  <div>
//    <h1>Home</h1>
//    <span>This will show inside a RouteView component if the parent has one</span>
//  </div>
//
```

```jsx
import { ROUTE_ACTION } from "react-agrouter";
// RouteViews can also be used in the route configuration
export default {
  "/": {
    [ROUTE_ACTION]: () => <RouteView>Default content</RouteView>,
    "detailed": () => <span>This will show inside a RouteView component if the parent has one</span>
  }
};
```
