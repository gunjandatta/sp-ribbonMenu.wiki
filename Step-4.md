### [[Previous Step|Step 3]]

# [myInfo.ts](https://raw.githubusercontent.com/gunjandatta/sp-ribbonbtn/master/src/myInfo.ts)

The [gd-sprest](https://gunjandatta.github.io) library has Helper components to make SharePoint development easier. We will be using the [Popover](https://gunjandatta.github.io/extras/bs/components/popover) Bootstrap component to display a menu when clicking on the ribbon button.

## Import the Components

```
import { Helper, Web } from "gd-sprest";
import { Components } from "gd-sprest-bs";
```

## Create the Component

The 'My Info' component will create the ribbon link. When clicked, the user's information will be pulled from the REST API and displayed in a modal dialog.

```
/**
 * My Info
 */
export const MyInfo = () => {
    // Create the ribbon button
    Helper.RibbonLink({
        id: "myInfo",
        title: "My Info",
        onClick: () => {
            // Display a loading dialog
            Helper.SP.ModalDialog.showWaitScreenWithNoClose("Loading Your Info...");

            // Get the current user's information
            Web().CurrentUser().execute(userInfo => {
                // Create the element to contain the user information
                let elUserInfo = document.createElement("div");
                elUserInfo.innerHTML = [
                    '<h1>' + userInfo["Title"] + '</h1>',
                    '<h3>Email Address: ' + userInfo.Email + '</h3>',
                    '<h3>Site Admin: ' + (userInfo.IsSiteAdmin ? "Yes" : "No") + '</h3>'
                ].join('\n');

                // Close the loading dialog
                Helper.SP.ModalDialog.commonModalDialogClose();

                // Display the user's information in a modal dialog
                Helper.SP.ModalDialog.showModalDialog({
                    title: "My Information",
                    html: elUserInfo
                });
            });
        }
    });
}
```

### [[Next Step|Step 5]]