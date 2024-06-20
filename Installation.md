## Download Latest

The required files will be available [here](https://github.com/spsprinkles/app-store/releases) for download.

## SPFx Solution

The application will require you to download the `app-store.sppkg` SPFx package.

### App Catalog

Add the SPFx package to the site collection or tenant app catalog. Deploy the SPFx package and make it available to all immediately.

Note - If you choose not to make it available, then you must add the app manually to the site. [Reference from Microsoft](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/tenant-scoped-deployment)

### Create Page

Access the site to store the message center items. Click on `New` and then `Page` to create a new modern page. Configure the page and click on the `+` icon to add a webpart. Find the `Solution Center` app under the `Advanced` section.

### Install Assets

![Installation Dialog](images/install-assets.png)

On initial load of the app, it will show you the installation dialog for creating the list.

#### Create List(s)

The application will store the items in a list. Click on `Install` to create the list for this application.

#### Create List Templates Sub-Web

This application will store lists associated with the application in a sub-web as a template. This is required for reuse of data sources, since all users will not have access to the original location of the application. Click on `Create Sub-Web` to create the subweb.

#### Security

![Security Dialog](images/security-dialog.png)

Once the list is installed and the sub-web is created, the installation dialog will be displayed since the custom groups do not exist. Click on `Security` to view lists and associated permissions. Click on `Configure` to create the custom security groups and default permission scopes for each of the lists. You can always revert to inhert the default permissions from the web by clicking on the `Inherit` button.