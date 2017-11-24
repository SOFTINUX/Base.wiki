# Basics
In extension project, a class should implement the `Infrastructure.IExtensionMetadata` interface, so that the application knows what the extension provides in matter of display (menu items)...

# Providing additional configuration to web application
Any implementation of the `ExtCore.Infrastructure.Actions.IConfigureServicesAction` interface allows you to define your injections to the web application services container. Please use Priority above 1000, the values below are reserved to project.

# Permissions, claims and policies

An extension defines its list of permission codes. We've created a partial class, `Infrastructure.Enums.Permissions` that defines some codes (from our Security extension), that you can extend by your own partial class to hold your permission codes constants.

Claims and authorization policies are created in application from these values (at application startup, the extensions configuration (available permissions) is stored/updated to database).

In your extensions controllers, use `Authorize `attribute from `Security.Common.Attributes`. Then provide your permission code, extension assembly short name (without the version and culture stuff) and access level (read-only or read-write).