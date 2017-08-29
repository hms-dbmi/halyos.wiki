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
2. `/services` : _contains any auxiliary methods that might need to be generalized throughout the app (i.e. distance between two GPS coords)_ 
3. `/views` : _contains the main views and **any components that are specific to a view**_

## The Views

The views are the main part of the application, and the one that you primarily need to concern yourself with as a developer. There are three main views: **profile**, **measurement**, and **risk score**.

+ profile: the main landing page for the patient, it includes demographic, environmental, and basic measurement information, as well as a view of all the risk scores. Additional env factors/measurement tiles can be added with relative ease.
+ measurement: the measurement view contains more specific information about a particular measurement, depending on the LOINC code that was specified in the url. this includes a graph, risk scores affected, and text for patient action.
+ risk score: this view dives deeper into a particular risk score. it includes "cards" for each of the measurements that affect a particular risk score and can include additional family history/relevant conditions (like smoking). risk scores are linked based on a unique key in the url and you can add additional risk scores to extend the site. 

### Most important rule
As you add to the application, if you find that some of your components are being used on more than one view, they need to be moved to the **components** root folder to keep everything organized. 

## Example: Adding a new component

Let's go through an example of how we might add a new component. Let's say we want to add a social media tile that allows users to tweet out environmental factors in their area from their profile view, and share their risk scores from the risk score views. 

___

We are going to assume that the component was designed extensibly so that whenever we want a social media plugin on one of the views, we can include our component. First, we want to identify in which views this component will be used: the profile and risk score views.

Okay, so we have more than one view that requires a component. Where should it go in the code structure though?
 
We could think about putting it in the profile view, but **don't**. According to our universal rule above, we need this component in more than one view, so it must be included in the _components_ root folder. 

From here, if there exists another folder for social media already, we can place the component in there. If not, it should be created and placed inside. Generally speaking, we always want to further compartmentalize our components after we get inside the _components_ root folder. 

Finally, our social media icon may require a function that finds a patient's location in human-readable form. This function might be useful in many places and can be considered a utility function. Therefore, we should place it in the _services_ folder. 

### Alternative Example

Now, let's say our social media component should be formatted specific to the profile page, so we only want this component in the profile view. Then, we can move our component into the `/views/profile/` folder. 

## Styling

The styling for each component is contained in the most directly enclosing folder. This means that if the styling is constrained to only one component, it should be in the same folder as the component. If this is application-level styling, it should be in the root _src_ folder. 

### Naming Style Files

When naming a style file, use the name of the enclosing file/folder that it is used in with the addition "-style.js". For instance, if you are adding some styling to the `Test_View.js` file, your style file should be called `Test_View-style.js`. 
___

As long as you keep in mind our universal rule, you'll be fine! 

Let me [(Vimig Socrates)](mailto:vimig.socrates@gmail.com) know if you have any questions/comments on the wiki! 
