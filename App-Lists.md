## Copying SharePoint Lists

For solutions that use SharePoint list(s) as a data source of the application, you can copy the list(s) as a template for others to consume. This will allow others to easily create these lists in the appropriate site where they plan to install the solution.

**_Note - The user must have manage or full permissions to the destination site in order to create the list(s)._**

### Add SharePoint List Template

![Edit App Details](images/edit-details.png)

For users listed as the developers of the application, an `Edit` button will be made available to them. Click on this button and then select the `Template` tab.

### Load Lists

![Load Lists](images/load-lists.png)

Type in the url of the site containing the lists, then press the `Load Lists` button. This will populate the dropdown with the available lists.

### Select List

![Select List](images/select-list.png)

Expand the dropdown and select the list you want to copy. This will only copy the structure and not the actual data of the list. Click on `Copy List` to create the template for this application. Repeat this for all lists required by the application.

#### Lookup Fields

![Lookup List Fields](images/lookup-list-error.png)

If a lookup field type is detected, the application will validate if the lookup list was added first. The order for list creation does matter to ensure list creation doesn't error. An error message will be displayed letting the user know to select the lookup list first.

#### List Copy Validation

![List Copy Validation](images/list-copy-validation.png)

After copying a list, a validation panel will be displayed with links to the template. Click on the `List Settings` to validate the content types, fields and views.

**_Note - The delete Lists button will only remove the template list created, not the source list. For solutions using multiple lists, it's recommended to delete them and test the full creation of all lists afterwards. Refer to the `Test Configuration` section._**

#### Reorder Lists

![Reorder Lists](images/reorder-lists.png)

After copying the list(s), you will have the ability to reorder them. Simply click on `Move Up` to reorder the list creation.

![Reorder Lists Update](images/reorder-lists-update.png)

**_Note - You will need to select the `Update Configuration` button to save the change._**

### Test Configuration

![Test Configuration](images/test-configuration.png)

For solutions utilizing multiple lists, it's recommended to test the configuration afterwards. This will validate the creation of all lists and fields are configured correctly. Simply click on `Test Configuration` to create the lists. After testing the configuration, a similar validation window will be displayed afterwards allowing you to access the list and settings for validation of the content types, fields and views.

![Test Configuration](images/test-configuration-validation.png)

#### Logging

![Test Logging](images/test-logging.png)

When creating the list configuration, the logging will be made available to allow the user to monitor what's going on in the background. Based on the list(s) being copied, this may take some time. This will allow the user to know the application didn't fail during this process.