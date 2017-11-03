# Basics
In extension project, a class should implement the `Infrastructure.IExtensionMetadata` interface, so that the application knows what the extension provides in matter of display (menu items)...

# Providing additional configuration to web application
Any implementation of the `ExtCore.Infrastructure.Actions.IConfigureServicesAction` interface allows you to define your injections to the web application services container. Please use Priority above 1000, the values below are reserved to project.

# Permissions, claims and policies

The names should be unique, so a permission is identified by a code (some text) and the origin extension. The claim value and policy name are unique because they gather the permission code, the origin extension assembly full name and the access level. To be redacted in detail later.