### [[Previous Step|Step 3]]

# [myInfo.ts](https://raw.githubusercontent.com/gunjandatta/sp-ribbonbtn/master/src/myInfo.ts)

The [gd-sprest](https://gunjandatta.github.io) library has Helper components to make SharePoint development easier. We will be using the [Popover](https://gunjandatta.github.io/extras/bs/components/popover) Bootstrap component to display a menu when clicking on the ribbon button.

## Import the Components

```
import { Helper } from "gd-sprest";
import { Components } from "gd-sprest-bs";
```

## Create the Component

The 'My Info' component will create the ribbon link. When clicked, the user's information will be pulled from the REST API and displayed in a modal dialog.

```
/**
 * Menu
 */
export const Menu = () => {
    // Create the ribbon button
    let elMenu = Helper.RibbonLink({
        id: "menu",
        title: "Menu"
    });

    // Render the popover menu
    Components.Popover({
        // Target the menu ribbon element
        target: elMenu,
        // Display the popover under the element
        type: Components.PopoverTypes.Bottom,
        // Reference the Bootstrap popover for additional details of popover options
        options: {
            // Must set this flag, since we are rendering html
            html: true,
            // Hide the menu when clicking outside of it
            trigger: "focus",
            content: () => {
                // Create the menu
                let menu = Components.Dropdown({
                    className: "ribbon-menu",
                    menuOnly: true,
                    items: [
                        {
                            text: "My First Link",
                            href: "#"
                        },
                        {
                            isDivider: true
                        },
                        {
                            isHeader: true,
                            text: "Click Events"
                        },
                        {
                            text: "Alert",
                            onClick: () => {
                                alert("This is an alert");
                            }
                        }
                    ]
                });

                // Return the menu element
                return menu.el;
            }
        }
    });
}
```

### [[Next Step|Step 5]]