Welcome to the Sandstorm wiki!

# Roadmap

The Sandstorm community has been working on a revival, and our coordination is taking place in a few different places.

* [Our new domain, sandstorm.org](https://sandstorm.org) - We are migrating things off of sandstorm.io.
* [Our blog](https://sandstorm.org/news/) is a good place to get up to date with major events.
  * Also see [Kenton's announcement](https://sandstorm.io/news/2024-01-14-move-to-sandstorm-org) about handing off the project to the community.
* [Our Mastodon](https://floss.social/@sandstorm) is a good place to stay up to date with minor events.
* [Mailing lists and Matrix](https://sandstorm.org/community) for support, app development news, etc. Note that we now have separate User group and Developer group mailing lists.
* [[Sandstorm Community Meetings]] - We virtually meet every week, and we take notes on our meetings. Join our mailing list or Matrix to find out how to attend.
* [Milestones](https://github.com/sandstorm-io/sandstorm/milestones) - a high level overview of our upcoming high level goals, each of which can contain multiple Github Issues.
  * As of May 2024, our roadmap is not well reflected in this list of Milestones. For now, connect with our community.

# Resources

Various resources for users and developers

## For most things: See external documentation website

* [docs.sandstorm.io](https://docs.sandstorm.io/) contains documentation on how to **use**, **develop apps** for, or **administer** Sandstorm.
* To edit the docs, submit pull requests to the `docs` folder in the [main Sandstorm repo](https://github.com/sandstorm-io/sandstorm). Preview docs changes by running [mkdocs](http://www.mkdocs.org/) on your computer. Read the [docs on the docs](https://github.com/sandstorm-io/sandstorm/tree/master/docs) for more info.

## App development

* Again, our docs are a great place to start for basic app development. We recommended [Vagrant-based development](https://docs.sandstorm.io/en/latest/vagrant-spk/packaging-tutorial/), but [raw packaging](https://docs.sandstorm.io/en/latest/developing/raw-packaging-guide/) is available if your needs differ.
    * You may want to look at the [[Qubes and Hybrid]] guide for some special tips:
        * If you have QubesOS, you will need to do raw packaging, as Vagrant isn't an option.
        * If you want to do raw packaging anyway, and you want vagrant users to be able to build your app.
* [[App Scrap Yard]] - apps that have been abandoned, but which may be useful for future app developers. Maybe they want to pick up where someone left off. Maybe they got a certain database to run that could be useful for a totally different project. Etc.
* [[Caddy]] - A web server we can use instead of Nginx for Sandstorm apps. Batteries included, simple and succinct configuration.
* [[React]] - Tips for making and packaging Sandstorm apps with React. Integrating Sandstorm, etc.

## How to contribute to Sandstorm core

* [[Pull Request - Code Review Procedure]] explains our approach to code ownership & review.
* [[Giving credit to other open source projects]] explains our approach to OSS license compliance for Sandstorm core.
* [[English language style guide]] explains how we capitalize, etc., with the text that a Sandstorm user sees.
* [[Using the Vagrantfile]] explains how to use Sandstorm in a virtual machine.

## Resources on the Sandstorm community

* [Speaker Kit - Lightning Talk](Speaker-Kit-Lightning-Talk) - Give a lightning talk near you, and help others learn about Sandstorm!
* [Testing a Sandstorm app or Sandstorm itself](Testing): Advice on how to test an app and give advice to make it even better.
* [Code of Conduct](Code-of-Conduct), currently just for the Sandstorm SF Bay Meetup group.
* [Sandstorm Talks](Sandstorm-Talks) that people have already given.
* [Meetup event checklist](Meetup-event-checklist) for making sure a Meetup event page has everything it needs.
* [Places to give a talk](Places-to-give-a-talk), a list of conferences and events where you can become more famous by talking about Sandstorm.
* [How to approve/review apps for the app market](How-to-approve-review-apps-for-the-app-market) - notes on what to look at when doing an app review.

## Other resources

* [Security non-issues](https://docs.sandstorm.io/en/latest/using/security-non-events/): A partial list of security issues that have _not_ affected Sandstorm. (NOTE that this is not a statement that Sandstorm is infallible! Read more within the page.)
* [Spring 2015 Sandstorm Usability Research](Spring-2015-Sandstorm-Usability-Research): The goal of the Spring 2015 Sandstorm Usability Research effort is to take apps in the Sandstorm app list and make sure they truly serve people's needs.
* [[Contributing to external projects]]: A quick guide for what to do, copyright-wise, for Sandstorm people to contribute to external open source projects.
* [[Responding to common questions]]: A quick guide for e.g. people who look at Sandstorm's Twitter account
* [[Manual testing for Sandstorm apps]]: A list of things to try when testing specific Sandstorm apps
* [[Sandstorm public services monitoring]]: Information for the Sandstorm team about our public services and how they are monitored.