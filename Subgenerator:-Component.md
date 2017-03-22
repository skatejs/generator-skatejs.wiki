# Component Generator

One of the very powerful concepts when component-izing your user interface is the ability to compose multiple components together, rendering the same UI in multiple places.  As you break things apart, you'll likely need to define multiple components besides the one that is generated for you.

## Usage

This generator only takes a single argument: the name of the component to create

```bash
yo skatejs:component my-new-component
```

<blockquote class="imgur-embed-pub" lang="en" data-id="a/4SsON"><a href="//imgur.com/4SsON"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

This will do a number of things:

1. Generate a new component file (`src/components/my-new-component/component.js`)
2. Generate a new scoped, Sass stylesheet for that component (`src/components/my-new-component/style.scss`)
3. Generate a test for for the component (`test/component/my-new-component-test.js`)
4. Import the new component into your `src/index.js` file and define it.

That last part is where things get a little tricky; see below for more details.

## Differences from React

If you're familiar with 

