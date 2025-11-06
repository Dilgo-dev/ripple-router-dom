# ripple-router-dom

[![npm version](https://img.shields.io/npm/v/ripple-router-dom.svg)](https://www.npmjs.com/package/ripple-router-dom)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> Declarative routing for [RippleJS](https://ripplejs.com)

A simple, lightweight, and fully reactive routing library for RippleJS applications. Inspired by the excellent API of `react-router-dom`.

## Installation

```bash
npm install ripple-router-dom
```

> **Note:** Requires `ripple` as a peer dependency

## Quick Start

```ripple
import { Router, Route, Link } from 'ripple-router-dom';

component Home() {
    <div>
        <h1>{"Home Page"}</h1>
    </div>
}

component About() {
    <div>
        <h1>{"About Page"}</h1>
    </div>
}

export component App() {
    <Router>
        <nav>
            <Link to="/">{"Home"}</Link>
            <Link to="/about">{"About"}</Link>
        </nav>

        <Route path="/" component={Home} />
        <Route path="/about" component={About} />
    </Router>
}
```

## API Reference

### Components

#### `<Router>`

The root component that manages navigation state. Wrap your entire app or routing section.

```ripple
<Router>
    {/* Your routes and navigation */}
</Router>
```

**Props:**
- `children: Component` - Child components (routes, links, etc.)

---

#### `<Route>`

Renders a component when the current location matches the specified path.

```ripple
<Route path="/" component={Home} />
<Route path="/about" component={About} />
<Route path="/user/:id" component={UserProfile} />
```

**Props:**
- `path: string` - Path pattern to match (supports dynamic params with `:param`)
- `component: Component` - Component to render when matched
- `exact?: boolean` - Whether to match exactly (default: `true`)

**Dynamic Parameters:**

Use `:paramName` syntax for dynamic route segments:

```ripple
<Route path="/user/:id" component={User} />
<Route path="/blog/:category/:slug" component={BlogPost} />
```

Access parameters using `useRouter()`:

```ripple
component User() {
    const router = useRouter();
    const userId = router.@params.id;

    <div>
        <h1>{"User Profile"}</h1>
        <p>{`User ID: ${userId}`}</p>
    </div>
}
```

---

#### `<Link>`

Creates a navigation link that doesn't reload the page.

```ripple
<Link to="/">{"Home"}</Link>
<Link to="/about" class="nav-link" activeClass="active">
    {"About"}
</Link>
```

**Props:**
- `to: string` - Destination path
- `children: Component` - Link content
- `class?: string` - CSS classes for the link
- `activeClass?: string` - CSS class added when link is active (default: `"active"`)

**Active Link Styling:**

The `activeClass` is automatically applied when the current path matches the link's `to` prop:

```ripple
<style>
    a.active {
        font-weight: bold;
        color: blue;
    }
</style>

<Link to="/" activeClass="active">{"Home"}</Link>
```

---

#### `<Navigate>`

Component for programmatic redirects. Executes navigation on mount.

```ripple
if (!isAuthenticated) {
    <Navigate to="/login" />
}

// With replace (doesn't add to history)
<Navigate to="/dashboard" replace={true} />
```

**Props:**
- `to: string` - Destination path
- `replace?: boolean` - Replace current history entry instead of pushing (default: `false`)

---

### Functions & Hooks

#### `navigate(path: string)`

Function for programmatic navigation.

```ripple
import { navigate } from 'ripple-router-dom';

<button onClick={() => navigate('/dashboard')}>
    {"Go to Dashboard"}
</button>
```

---

#### `useRouter()`

Hook to access the router context in components.

```ripple
import { useRouter } from 'ripple-router-dom';

component UserProfile() {
    const router = useRouter();

    // Access current pathname
    const currentPath = router.@pathname;

    // Access route parameters
    const userId = router.@params.id;

    <div>
        <p>{`Current path: ${currentPath}`}</p>
        <p>{`User ID: ${userId}`}</p>
    </div>
}
```

**Returns:**
```typescript
{
    pathname: Tracked<string>,  // Current pathname (reactive)
    params: Tracked<Record<string, string>>  // Route params (reactive)
}
```

---

## 📖 Examples

### Basic Routing

```ripple
import { Router, Route, Link } from 'ripple-router-dom';

component Home() {
    <div>
        <h1>{"Home"}</h1>
        <p>{"Welcome to the home page!"}</p>
    </div>
}

component About() {
    <div>
        <h1>{"About"}</h1>
        <p>{"Learn more about us."}</p>
    </div>
}

export component App() {
    <Router>
        <nav>
            <Link to="/">{"Home"}</Link>
            {" | "}
            <Link to="/about">{"About"}</Link>
        </nav>

        <Route path="/" component={Home} />
        <Route path="/about" component={About} />
    </Router>
}
```

### Dynamic Routes

```ripple
import { Router, Route, Link, useRouter } from 'ripple-router-dom';

component UserProfile() {
    const router = useRouter();
    const userId = router.@params.id;

    <div>
        <h1>{"User Profile"}</h1>
        <p>{`Viewing profile for user: ${userId}`}</p>
    </div>
}

export component App() {
    <Router>
        <nav>
            <Link to="/user/123">{"User 123"}</Link>
            <Link to="/user/456">{"User 456"}</Link>
        </nav>

        <Route path="/user/:id" component={UserProfile} />
    </Router>
}
```

### Programmatic Navigation

```ripple
import { Router, Route, navigate } from 'ripple-router-dom';
import { track } from 'ripple';

component LoginForm() {
    let username = track('');
    let password = track('');

    const handleSubmit = () => {
        // Simulate login
        if (@username && @password) {
            navigate('/dashboard');
        }
    };

    <div>
        <h2>{"Login"}</h2>
        <input
            type="text"
            value={@username}
            onInput={(e) => @username = e.target.value}
            placeholder="Username"
        />
        <input
            type="password"
            value={@password}
            onInput={(e) => @password = e.target.value}
            placeholder="Password"
        />
        <button onClick={handleSubmit}>{"Login"}</button>
    </div>
}

component Dashboard() {
    <div>
        <h1>{"Dashboard"}</h1>
        <button onClick={() => navigate('/')}>{"Logout"}</button>
    </div>
}

export component App() {
    <Router>
        <Route path="/" component={LoginForm} />
        <Route path="/dashboard" component={Dashboard} />
    </Router>
}
```

### Protected Routes

```ripple
import { Router, Route, Navigate } from 'ripple-router-dom';
import { track } from 'ripple';

component ProtectedPage() {
    let isAuthenticated = track(false); // Replace with real auth logic

    if (!@isAuthenticated) {
        <Navigate to="/login" />
    }

    <div>
        <h1>{"Protected Content"}</h1>
        <p>{"You can only see this if authenticated"}</p>
    </div>
}

export component App() {
    <Router>
        <Route path="/protected" component={ProtectedPage} />
        <Route path="/login" component={LoginForm} />
    </Router>
}
```

### Active Link Styling

```ripple
import { Router, Route, Link } from 'ripple-router-dom';

component Navigation() {
    <style>
        nav {
            display: flex;
            gap: 20px;
            padding: 20px;
            background: #f0f0f0;
        }

        a {
            text-decoration: none;
            color: #333;
            padding: 10px 15px;
            border-radius: 4px;
            transition: all 0.2s;
        }

        a.active {
            background: #007bff;
            color: white;
            font-weight: bold;
        }

        a:hover {
            background: #e0e0e0;
        }

        a.active:hover {
            background: #0056b3;
        }
    </style>

    <nav>
        <Link to="/" activeClass="active">{"Home"}</Link>
        <Link to="/about" activeClass="active">{"About"}</Link>
        <Link to="/contact" activeClass="active">{"Contact"}</Link>
    </nav>
}

export component App() {
    <Router>
        <Navigation />
        <Route path="/" component={Home} />
        <Route path="/about" component={About} />
        <Route path="/contact" component={Contact} />
    </Router>
}
```

## 🛣️ Roadmap

- [ ] Query parameter support (`?key=value`)
- [ ] Wildcard routes (`*`)
- [ ] 404 / fallback routes
- [ ] Lazy loading
- [ ] Better nested routes
- [ ] Scroll restoration
- [ ] Hash routing mode

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

MIT © Dilgo-dev

## 🙏 Acknowledgments

- Inspired by [react-router-dom](https://reactrouter.com/)
- Built for [RippleJS](https://ripplejs.com)
- Created with ❤️ for the Ripple community

---

**Enjoy routing with Ripple! 🌊**
