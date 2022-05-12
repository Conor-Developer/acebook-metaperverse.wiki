******Using the Connect-Flash Module to display messages in Nodejs:******

If you are wanting to display messages to the user in response to certain actions,\
you can use the connect-flash module.

We wanted to display a message to a user in the UI who had entered an incorrect password,\
so put it in the sessions controller as a 'pop-up' message using:

**req.flash("message", "Invalid Credentials");**

requiring the flash module, in an (isMatch) else statement,\
which then re-routed the user back to new/sessions to re-enter their details.

A useful package for displaying messages in the UI.

Here is a link to the documentation for setting up connect-flash =>

https://www.npmjs.com/package/connect-flash

