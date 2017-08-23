# Code Structuring

The code is structured using a [domain-based](https://marmelab.com/blog/2015/12/17/react-directory-structure.html) approach rather than the default nature (component) based approach found in all starter packs. This leads to better code organization.

There is only one rule with this code structure: 

**Files can only be used by their enclosing root folder**  
(Don't worry, this is explained below!)

```
/build
/node_modules
/public
/src
  index.js
  index.css
  App.css
  App.test.js
  Header.js
  Main.js
  setupTests.js
  /components
    /graphs
      Past-To-Future-Graph.js
      ...
    /logos
      Pollen.js
      ...
  /services
  ...
  /views
    /measurement
      Measurement_View.js
      ...
    /risk
      Risk_View.js
      Measurement_Card.js
      /style
        Measurement_Card.css
        ...
      ...
    /profile
    ...
```

The overall structure of the application is shown above. If you're familiar with React, you know that all of our code is under the `/src` folder. It contains three main folders:  
1. `/components` : _contains all components that are common to the application_
2. `/services` : _contains 
3. `/views` : 

The 