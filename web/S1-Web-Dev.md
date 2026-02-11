The pages describe node-based JS framework (Vite and Express) to create simple web applications that make use of database.

# Node Installation

# Package.json

```bash
npm create vite@latest my-uni --template vanilla
```
When you run `npm create vite@latest my-uni --template vanilla`, you get a `package.json` that is stripped down to the essentials for handling static files (HTML, CSS, JS). In a static project, **Vite** acts as a middleman. You write clean, organized code; Vite watches your changes and, when you're ready, squashes it all down into a handful of optimized files that any basic web server can understand and execute.

The `package.json` file:
```json
{
  "name": "my-uni",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "devDependencies": {
    "vite": "^6.0.0"
  }
}
```

**The Breakdown**

1. Metadata: The Identity
   - "name": This is just the name of your project folder. If you ever published this to the npm registry, this would be its unique ID.
   - "private": true: This is a safety switch. It prevents you from accidentally publishing your project to the public npm registry.
   - "version": A starting point for semantic versioning. Since you’re just starting, it’s at 0.0.0.

2. The Engine: "type": "module"
   This tells Node.js to treat your .js files as ES Modules. This allows you to use the modern import and export syntax directly in your browser without needing old-school workarounds.

3. The Instruction Manual: "scripts"
   This is where the magic happens. Instead of typing long commands in your terminal, you use these shortcuts:
   - dev: Runs npm run dev. It launches a local development server (usually at localhost:5173) that updates instantly as you save files. 
   - build: Runs npm run build. This takes your source files and "bundles" them into a dist folder. It minifies your code (makes it tiny) so it loads fast for users. 
   - preview: Runs npm run preview. This lets you see what your "built" site looks like locally before you actually deploy it to a host like Vercel or Netlify.

4. The Toolkit: "devDependencies"
   You’ll notice Vite is listed under devDependencies and not dependencies. 
   - devDependencies: Tools needed only while you are developing the site (like the compiler and local server). 
   - dependencies: Code that the actual website needs to run in the user's browser (like React or Lodash). Since this is a static "vanilla" project, the browser handles the JS itself, so we don't need any external runtime dependencies.
---

