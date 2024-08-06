## Flow Customizations

For Power Automate Flow packages, the application will have the ability to set the variables and repackage it. The flow will need to be architected in a way that it uses variables for easier reuse.

**_Note - It's recommended to clear out variables before exporting the package._**

### Customize Package

![Customize Package](images/customize-package.png)

The developer(s) of the flow package will have the ability to select the variables to customize. Click on the `Customize Package` button to view the available variables for the flow.

**_Note - This is only visible for Power Automate solutions._**

### Select Variables

![Select Variables](images/select-variables.png)

Not all variables require static values. Click on the dropdown and select the variables that will need to be configured, and click on the `Save` button.

### Generate Package

![Generate Package](images/generate-package.png)

For users wanting to reuse the flow, click on the `Generate Package` button.

**_Note - The `Generate Package` button will only be visible if variables have been selected. Otherwise, the user can download the original flow package._**

### Generate Package Form

![Generate Package Form](images/generate-package-form.png)

The form will display the selected variables to configure. A value is not required and can be setup after the flow is imported. Fill in the values and click on the `Generate` button to create the `.zip` package file.