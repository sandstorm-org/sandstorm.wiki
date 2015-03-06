# Table of contents

Anyone who uses Sandstorm can test out new Sandstorm apps and features! Consider it our open beta program.

The feedback that you provide will help make Sandstorm and the apps better, easier to install, and more lightweight. There is room for technical feedback, usability feedback, performance feedback, and platform consistency feedback, just to name a few. Therefore truly anyone who has used any app on Sandstorm can be helpful in making other apps better, even if you have no programming background or formal technology education.

This page has three sections:

* How to find apps that need testing
* What to look for when testing a Sandstorm app
* How to deliver feedback to app packagers/authors

# How to find apps that need testing

The most straightforward ways to find apps that need testing is to look in the [Sandstorm App List](https://sandstorm.io/apps/). Install an app, and try it. You can do so on the demo server or your own.

(soon to be true:) If you're interested in testing alpha-level apps which may have bugs, but which may also have exciting functionality that you can't get anywhere else, **join the [sandstorm-testing]() email list**. If you're an **app author** or **app packager** looking for people to test your new package, please email a link to _sandstorm-testing_!

# What to look for, when testing a Sandstorm app

Make sure the app is as Sandstorm-y as possible. See the [Sandstorm App Developer Handbook](Sandstorm-App-Developer-Handbook) for tips on how great Sandstorm apps work. Particularly, make sure the app:

* Integrates with Sandstorm login.

* Defines an instance in a way where sharing instances is a sensible thing to do

* Avoids implementing internal access control, relying on Sandstorm for that.

Check for features in the interface which don't make sense under Sandstorm, like:

* Login buttons, since Sandstorm should automatically log the user in.

Check for HTML security issues that will eventually be disallowed:

* The app should not embed third-party resources. Note that if it does need to embed some, this suggests that Sandstorm should grow support for that third-party resource. One example of this is Gravatar.



```
- Check for features exposed in the UI which don't make sense under Sandstorm, e.g. login buttons.
- Check that app doesn't embed external resources (eventually this will be disallowed).
- Check that app doesn't use excessive disk space.
- Check that the app makes appropriate use of Sandstorm features (e.g. web publishing) where appropriate.
- Download a backup, look at the contents, see if there's anything there that doesn't belong in user data. Keep in mind that storing non-instance-specific data in /var is bad because:
  * It will not be upgraded when the user upgrades the app.
  * The data is duplicated for every instance, wasting space.
  * On managed hosting, this data is charged against the user's quota.
- (probably more things)

```