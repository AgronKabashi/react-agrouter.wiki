### Initializing the router
```jsx
import { Router } from "react-agrouter";
import routes from "./routes";

...
  <Router routes={routes} />
...
```
For documentation regarding setting up routes, please [head over to agrouter's Wiki pages.](https://github.com/AgronKabashi/agrouter/wiki/Configuring-Routes)


### Linking
```js
import { Link } from "react-agrouter";

const Navigation = () => (
  <nav>
    <Link to="/">Home</Link>
    <Link to="/about" className="active">About</Link>
  </nav>
);
```