## Main permissions

These permissions are requested at the installation or when updating.

Internal Id | Permission                   | Explanation
----------- | ---------------------------- | ----------------------------
`downloads` | Access download API          | Needed for downloading (saving) the SVG image

## Hidden permissions
Additionally it requests these permission, which are not displayed in Firefox when installed, as they are not a serious permission.

Internal Id | Permission                   | Explanation
----------- | ---------------------------- | ----------------------------
`activeTab` | Access current tab website   | Needed for getting the URL of the current website
`storage`   | Access local storage         | Needed for saving options
`menus`     | Modify browser context menus | Needed for adding context menus "Create QR code from selection" (etc.)
