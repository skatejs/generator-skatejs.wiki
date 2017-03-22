# Component Generator

One of the very powerful concepts when component-izing your user interface is the ability to compose multiple components together, rendering the same UI in multiple places.  As you break things apart, you'll likely need to define multiple components besides the one that is generated for you.

## Usage

This generator only takes a single argument: the name of the component to create

```bash
yo skatejs:component my-new-component
```

![Component Subgenerator Basic Usage](http://i.imgur.com/Gxol4kW.gif)

This will do a number of things:

1. Generate a new component file (`src/components/my-new-component/component.js`)
2. Generate a new scoped, Sass stylesheet for that component (`src/components/my-new-component/style.scss`)
3. Generate a test for for the component (`test/component/my-new-component-test.js`)
4. Import the new component into your `src/index.js` file and define it.

That last part is where things get a little tricky; see below for more details.

## Automatically Defining Components

Part of Webpack's power is the fact that, instead of pointing the tool at a directory to assemble, you instead give it an entrypoint; everything that is imported from that file (and from those files) are built into your output.  This, however, means that your new component needs to be imported!

Instead of forcing you, dear reader, to remember to import and define the component manually, the generator will do this for you! You will be prompted before any changes to your files are made, though, and can easily see the difference between the before/after and choose to refuse the changes if you're not comfortable with the tool doing it automatically.  As you can see in the GIF above, two new lines are provided; importing and then defining the new component. It will not be included in your package if those are not present, so if you decide not to allow the generator to modify your files, you will need to do those steps yourself.
