This page will explain why is the new project generator needed and how everything is put together.

## Architecture

Lets understand the parts and what they are used for.

### Features
Feature folders are the way we organize the pages.  Each feature has a .html and a .js page.  The structure of components and elements for a route are implemented here.  Essentially these are considered controllers that glue all the data and views together. 

### Elements
Elements are part of the web component stack.  They should have little to **no** dependencies.  This must be highly reusable and flexible/configurable enough to be used for any number of projects.  Consider keeping them small as the purpose to to create HTML components similar to the standard HTML tags.

### Mix-ins
These are implemented functions that can be added to a class.  If multiple classes will need a function as it's own, then a mix-in would be preferred than a service.  The main use of these right now are for components.

Related Links:
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes#Mix-ins

### Components
Like elements, components are web component implementations that have dependencies on services and elements. UI interactions is suggested to be implemented here as well.  The option for a component to subscribe for its own data or be passed in from a controller is up to the developer. 

### Services
All/as much business logic should be implemented in these services.  Should not be tied to the UI.  Data retrieved from the backend and modeled for the front end.  Miscellaneous functions and features can also be put into a service.  Services can be used and shared across files to not repeat code.

### Build Process
This is the process that builds and packs all the files needed to run the app.  This helps to compress all the files for faster download times as well.

***

## Step by Step process

1. The pre build process will take all the HTML pages and cache them into a new Map() function.  This will allow the HTML to get presented to the user much faster than downloading them as needed.  With web components being registered before hand this is perfect to only render to the DOM what is needed, not use up memory or waiting for a fetch call.
2. The next step will be for All JS files that include Services, Elements and Components to be tied to the main.js file so Webpack can bundle the files into one.
3. The bundle process will include any asset files(Images etc.) and templates needed.  The dist/ folder will be created.
4. Once bundled, the dist/ folder will have everything needed to deploy the application.

## Folder purpose

### /assets
This is where images, documents etc. will go and be referenced. The folder assets can be found in the root directory.

### /dist

This is a generated folder by `webpack` that will bundle all the files in the `/src` folder for release.  

### /src

This is where all the source code goes

### /src/components

All project specific custom elements will go here.  They have dependencies that are tied to the project. Make sure it is referenced in the folders `index.js`

### /src/css

CSS files can be placed and organized here

### /src/elements

custom made elements that are dependency free can go here.  You can drag and drop the files here or build your own.  Make sure it is referenced in the folders `index.js`

### /src/features

Route controller logic and the html for that page should be here.  If you do not need to use routing, then consider just editing the `/src/index.html` page and updating the `/src/main.js` file.

### /src/services

All business logic should be contained in these services.  Fetch calls, modeling data for the view, etc.  Make sure it is referenced in the folders `index.js`

### /src/templates

If a component has a lot of html that you do not want to maintain in the component file, consider putting the HTML here in its own file and referencing it with the `HTML-loader` webpack service.  These are not feature pages so putting the HTML in a `<template>` tag is not supported or required. You are not limited as the `HTML-loader` service only returns the HTML as a string.  

### /test

All unit testing is done here for components, elements and services.  Uses Karma with Mocha/Chai/Sinon

