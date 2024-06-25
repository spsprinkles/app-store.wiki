## Overview

The solution center app is a way for users to showcase their applications/solutions regardless of the platform. The goal of this app is to provide details of the application and screen shots for users to view, as well as guides for installing and reusing them. Additionally, the application will have the ability to take user requests for new applications to be developed. This is a way for non-developers/power-users to submit ideas for consideration.

## User Types

Based on the user type, you will be able to take different actions against the application.

### Admin/Manager

Admins/Managers will be shown a `Settings` menu to help access the backend lists. They are responsible for reviewing requests and ensuring they meet their governance. Applications submitted must contain the appropriate information in order to follow the client's governance for sharing applications. A recommended list of requirements for app requests are:

* Must have details clearly defining what the app purpose is
* Must have screen shots (if applicable)
* Must have an install/configuration guide that is clear for users to follow

### User

Users will be able to submit their application to be showcased by the application. Additionally, non-technical users will have the ability to submit a request for an application to be built.

## New Request

This section will go over adding a request for an application to be created.

### Add a Request

![Add a Request](images/add-request.png)

A request must be approved before the development team is able to create it. To add a request, click on the `Add Request` button.

#### New Request Form

![New Request Form](images/add-request-form.png)

Fill out the new request form and click on `Create` to submit the request for approval. The description must provide enough detail for the application to be considered for creation.

#### View Requests

![View Requests](images/view-requests.png)

To view any app requests, click on the `View Requests` button. This will show all requests made by the user w/ its current status.

![View User Requests](images/view-user-requests.png)

#### Approving/Rejecting Requests

TBD - This is still in development

## New Application

This section will go over adding an application to the solution center.

### Add a New Application

![Add New Application](images/add.png)

To add a new application, click on the `Add` button.

#### Add New Application Form

![Add New Application Form](images/add-new-form.png)

Fill out the required fields and click on `Create` to submit the application for approval.

##### Adding Images

![Add Images](images/add-image.png)

It's recommended to add as many screen shots for your application. This is important for other users to view before installing it. To add an image, simply click on the gray area below "Icon" or "Screen Shot X". A file explorer window will be opened for you to select the image file to add.

![Add Images](images/add-image-base64.png)

Once selected, you will see the base64 (string) value of the image. The application stores the string value of an image due to Flow3 download restrictions in restricted environments. This will ensure the image is visible when working in an environment that has Flow3 enabled.

##### Installation Guides

It's important to also include installation and/or user guide(s) based on the application type. For Flow and Power Apps, it's recommended to make this part of the approval process to ensure users know how to import and configure the solution.

![Add Images](images/add-files.png)

To add attachments associated with the application, click on the `Attachments` tab and select the `Upload Icon` to add files.

## Copying SharePoint Lists

For solutions that use a SharePoint list as a data source of the application, you can copy the list(s) as a template for others to consume. This will allow others to easily create these lists in the appropriate site where they plan to install the solution.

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

## Create SharePoint Application List(s)

For solutions using the SharePoint List Template option, once a template is added for an application then the `Deploy Dataset` button will be visible.

![Deploy Dataset](images/deploy-dataset.png)

### Create SharePoint List(s)

![Create SharePoint Lists](images/create-sp-lists.png)

Enter the web url of the site the application will be deployed to, then click on `Start Copy`.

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