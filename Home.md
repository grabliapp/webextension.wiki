# Why do you release web extension here, but not in official webstores?

We try to publish extension in all official webstores, but not all can accept.

It is bypass way to use grabli app, because some security polices webstore can restrict using this webextension.

Here you can find the information how to install webextension not from official stores.

# Why they can restrict distribution

Grabli app web extension allows to run a user script into a browser only after the confirmation such intent, but security polices restrict such using. They allow using only local scripts, that were packed within webextension code.

Grabli app has two type of scripts - `public` and `private`. User can use community experience on own risk, but grabli app web extension never run script in user browser before confirmation this action.

The more our security team can mark `public` script as `validated` that will confirm the security check.