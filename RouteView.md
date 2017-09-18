RouteViews represents a view/content for a specific route segment.

When agrouter processes an uri it will generate an array with data for each segment. The data is processed and out we get a new array with the results of those route segments that generated React components.

For instance, if the user navigates to `/about` the final result of that process could be':
```js
[HomeComponent, AboutComponent]
```

RouteView component will extract its content from this array so the first one in the hierarchy will render the content from the first item in the array and the second one from the second and so on.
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

You're not forced to import RouteViews into your components to accomplish this, it can be done outside in the route definition if you want to keep your components as clean as possible.