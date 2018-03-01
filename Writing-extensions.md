# Basics
In extension project, a class should implement the `Infrastructure.IExtensionMetadata` interface, so that the application knows what the extension provides in matter of display (menu items)...

# Menu groups and menu items
Menu groups are ordered by position then alphabetically. They're not displayed if they contain no menu items.
The first occurrence of a menu group defines the associated icon.
Menu items (of a menu group) are ordered by position.

# Providing additional configuration to web application
Any implementation of the `ExtCore.Infrastructure.Actions.IConfigureServicesAction` interface allows you to define your injections to the web application services container. Please use Priority above 1000, the values below are reserved to project.

# Permissions, claims and policies - not up-to-date, TO REWRITE

An extension defines its list of permission codes.

Claims and authorization policies are created in application from these values (at application installation (that we'll handle later, for now we have a REST API to update database), the extensions configuration (available permissions) is stored/updated to database).

In your extensions controllers, use `Authorize `attribute from `Infrastructure.Attributes`. Then provide your permission code, extension assembly short name (without the version and culture stuff) and access level (read-only or read-write).

You will be able to use it to filter menu items too (work in progress, issue [#9](https://github.com/SOFTINUX/Base/issues/9)).