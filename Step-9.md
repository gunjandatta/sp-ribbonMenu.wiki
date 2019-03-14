### [[Previous Step|Step 8]]

# Demo

Now that we have built the solution, we'll demo it in SharePoint Online. These solutions are designed to work in SP 2013 and SharePoint Online Classic Pages only. For modern pages, you will need to use a SPFx project. Make sure you view the site in "Classic Mode".

## Copy Assets

The custom action's configuration has the ```demoRibbonMenu.js``` file in the ```~site/siteassets``` folder. Copy the file to the site assets folder.

## Install the Solution

### Load the Library

Press F-12 to access the browser's console. Type the following into the console:

```
var s = document.createElement("script"); s.src = "/sites/demo/siteassets/demoRibbonMenu.js"; document.head.appendChild(s);
```

This will load our library and make the ```DemoRibbonMenu``` global variable available.

### Create the Custom Action

Create the custom action by installing the solution.

```
DemoRibbonMenu.Configuration.install();
```

_Note - If you are using IE, the 'Promise' library will need to be included. Reference the [webpack configuration](https://gunjandatta.github.io/dev/webpack) documentation for additional details._

[[https://github.com/gunjandatta/sp-ribbonMenu/blob/master/images/installSolution.png|alt=install solution]]

## View Ribbon Menu Button

After refreshing the page, the ```Menu``` ribbon link will be available.

[[https://github.com/gunjandatta/sp-ribbonMenu/blob/master/images/ribbonButton.png|alt=ribbon button]]

Clicking on the link will display the menu.

[[https://github.com/gunjandatta/sp-ribbonMenu/blob/master/images/menu.png|alt=menu]]

## Uninstall the solution

To uninstall the solution, simply run the following:

```
DemoRibbonMenu.Configuration.uninstall();
```

[[https://github.com/gunjandatta/sp-ribbonMenu/blob/master/images/uninstallSolution.png|alt=uninstall solution]]