# Frontend fundamentals

**In one line:** one small Astro site, where each of us builds one page by hand in a different framework, until the fundamentals below feel comfortable.

This is a draft from our discussion on 2026-12-06. It is ours to edit.

## What we are building

- One Astro site, in the `site/` folder. Astro holds the pages. Svelte and React components do the work inside them.
- SiclePop builds one page in Svelte. UkuWiwi builds one page in React.
- What each page is, and what it looks like, is decided by its owner when their track is written. It is not decided here.
- The two pages do not depend on each other.

The work comes in three pieces. The second and third can be done in either order, each by one person.

1. **The site shell.** The tooling, both frameworks added, and one empty page that builds. SiclePop does this, so UkuWiwi only has to pull.
2. **A page in Svelte.**
3. **A page in React.**

## Choices

| Choice | What we chose | Why |
| --- | --- | --- |
| Site framework | Astro 7, building static files only | One site can host both frameworks. Its own page files stay thin, so the learning stays in Svelte and React. |
| Component frameworks | Svelte and React | Each of us learns a different one. The ideas are the same, so we can read each other's work. |
| Language | TypeScript, on Astro's `strict` preset, with the type check run before every build | Mistakes show up before the browser does. |
| Node | Version 26, fetched by pnpm for this project | It is the active long-term version. Nobody installs Node by hand. |
| Package manager | pnpm 12, with the exact version pinned in the package file | Both machines, and later the pipeline, run the same version. |
| Styling | Plain CSS | One new thing at a time. |
| Line endings | The same on both machines, set by one rule that goes in first | Windows and macOS stop disagreeing before there is code to disagree about. |
| Folders | One components folder per framework | It is clear which framework a file belongs to. |

## The fundamentals

The list is the same for both frameworks. Only the syntax differs.

1. **Components with typed inputs.** The unit of reuse, with a contract the compiler checks.
2. **State.** Data that changes, and makes the page redraw when it does.
3. **Events.** How something the user does reaches our code.
4. **Derived values.** Work a value out from state. Do not keep a second copy that can go stale.
5. **Showing things conditionally, and showing lists.** The page is a function of the data.
6. **Forms and validation.** Where input we cannot trust comes in. Checks in the browser help the user. They do not protect a system.
7. **Composition.** Data flows down to a child component, and events flow back up.
8. **Loading in the browser.** What gets sent to the browser, when it runs, and what the build output holds.

## Not yet

Each of these waits for a piece of work that needs it.

- Tests
- Tailwind and component libraries
- Linting and formatting
- Deploying the site
- Fetching data, with its loading and error states
- State shared between the two pages
- Rendering on a server

## What done looks like

### The site shell

- A fresh clone and one install command give a working site, on Windows and on macOS.
- The type check and the build both pass.
- The build output is plain static files.

### Each page

- Every fundamental above shows up at least once, and the page's owner can point to where and say why.
- The type check and the build both pass.
- The owner has looked at the build output and knows what the browser receives.
