### Edit a block's body
1. Go to `Structure` -> `Block layout` -> `Custom block library`
1. Unfortunately not all of them just show up so you'll need to search for the block that you want to edit. So to find the block enter the block name in the `Block description` field and click `Apply`
1. On the right click 'Edit'
1. Edit the block body and save it

**NOTE**: You can not edit the block body from the Block layout page. You have to do it from the Custom block library page.

### Adding a navigation block to the right sidebar
1. Go to `Structure` -> `Block layout` -> `Block Visibility Groups`
1. Click `Add block visibility group`
1. Enter the name of the block, for example `DCO-DS Navigation`. It'll automatically generate the machine readable version
1. Click `Only one condition must pass`
1. Click `Save`
1. Click `Edit` to the right of the group you just created
1. Click `Add new condition`
1. Click `Term` in the popup
1. Search for the term you want to apply (might be two, example `DCO-DS` and `DCO-DS Internal`)
1. Go to `Structure` -> `Block layout` -> `Block layout`
1. Find the `Sidebar second` section
1. Click `Place block`
1. Start typing the name of the custom block, for example `DCO-DS` and it should find your custom block
1. Click `Place block` next to the block you want to place, a dialog box will appear
1. Unclick `Display title`
1. In `Condition group` find the term group you just created
1. Click `Save block`