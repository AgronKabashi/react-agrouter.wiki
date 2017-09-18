### Initializing the router
```jsx
import { Router } from "react-agrouter";
import routes from "./routes";

...
  <Router routes={routes} />
...
```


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