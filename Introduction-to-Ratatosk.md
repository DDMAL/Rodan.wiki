One of the more confusing aspects of the Rodan client/server API interaction is the role of the [Ratatosk Framework](http://github.com/wireload/Ratatosk) in the Cappuccino client. This Framework handles the bulk of the client-server interaction, and so this page will attempt to clarify just how this interaction works.

Both the Rodan client and server are based on the Model-View-Controller design pattern. (Django calls itself "Model-Template-View" [but it's the same thing](https://docs.djangoproject.com/en/dev/faq/general/#django-appears-to-be-a-mvc-framework-but-you-call-the-controller-the-view-and-the-view-the-template-how-come-you-don-t-use-the-standard-names)).

To illustrate the interaction between the client and server, consider the process of creating a new Project using the Rodan client application. When the user creates a new Project in the client application, a new Objective-J object is created (via `[[Project alloc] init]`). Since we want this project to persist on the server side as well, we need to have some way of synchronizing both the client and server, creating server-side instances of the project when a client-side model is created. This is the function of Ratatosk.

In the Rodan client, the `Project` model extends the `WLRemoteObject` class from Ratatosk. This is the base object for models. On this model we implement two methods, `+remoteProperties` and `-remotePath`. Respectively, these methods provide the mapping between the client-side object fields and the server-side object fields, and the path to the server where the client-side object can map itself. Let's look at this closer.

Suppose we have the following Project model:

```objective-j
@implementation Project : WLRemoteObject
{
    CPString   pk           @accessors;
    CPString   projectName  @accessors;
}

+ (CPArray)remoteProperties
{
    return [
        ['pk', 'url'],
        ['projectName', 'name']
    ];
}

- (CPString)remotePath
{
    if ([self pk])
        return [self pk];
    else
        return @"/projects/";
}

@end
```