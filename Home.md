Welcome to the [rbot](http://ruby-rbot.org/) wiki, here you will find end user and developer documentation. Rbot is a [IRC](http://en.wikipedia.org/wiki/Internet_Relay_Chat) [Bot](http://en.wikipedia.org/wiki/IRC_bot) written in [ruby](https://www.ruby-lang.org/en/), to get an idea of what rbot is capable of see a [[list of features|Features]] or an [[example session|ExampleSession]]. Rbot is [dual licensed](https://github.com/ruby-rbot/rbot/blob/master/COPYING) MIT+ack or GPLv2.

## Getting Rbot

Right now there is no current release of rbot so the best way to get it is through [git](http://git-scm.com/), checkout the [ruby-rbot/rbot](https://github.com/ruby-rbot/rbot) (master) repository on github. Using git you can download this repository locally and easily keep it up-to-date.

The current development version is pretty stable, solves lots of issues which are present in the last releases 0.9.15 and 0.9.10, also providing lots of new exciting features. Download a copy of the repository with

```sh
git clone git://github.com/ruby-rbot/rbot.git
```

You can run rbot by the `launch_here.rb` script in the resulting `rbot/` directory, but first make sure to fulfill the prerequisites (see [[install guide|InstallGuide]]).
To update your copy at a later date run

```sh
git pull
```

from the rbot directory.

If you are for some reason unable to use git directly you can also [download a snapshot](https://github.com/ruby-rbot/rbot/archive/master.zip) of the repository as a zip archive.

## Help Using Rbot

* The Detailed [[Install Guide|InstallGuide]], helps with getting the bot up and running.
* The [[Migration Guide|MigrationGuide]], read if you are upgrading from an earlier version.
* If you have trouble the [[Troubleshooting]] page might already address your problem.
* [[Using Rbot|UsingRbot]], a general introduction to using Rbot.
* Help using the [[configuration system|UsingConfig]].
* [[Documentation|Permissions]] of rbots authentication and permission system.
* Help with specific plugins: [[Reaction|Plugin:Reaction]], [[Quiz|Plugin:Quiz]], [[RSS|Plugin:RSS]], ...

## Development

Here you'll find technical help for rbot and plugin development:

* The [API Documentation](http://ruby-rbot.org/rdoc/framed)
* [[Using GIT|Develop:UsingGit]]
* Introduction to [[Plugin Development|Develop:PluginDev]]
* Detailed documentation of the [[permission system|Permissions]]
* [[Filters|Develop:Filters]] allow to declare data streams and filters to modify them in a modular way.
* The Integrated [[Web Service|Develop:WebService]]

## Support

* To report bugs use the [Issue Tracker](https://github.com/ruby-rbot/rbot/issues) at github.
* IRC: If you want to get in touch with other rbot users or developers join #rbot on chat.freenode.net ([webchat](https://webchat.freenode.net/?channels=rbot)). If you want to try it for yourself, there is a running `rbot` instance that runs the latest version (also named `rbot`).
* [User Group](http://groups.google.com/group/rbot): To subscribe sent a mail to `rbot+subscribe@googlegroups.com`, unsubscribe with `rbot+unsubscribe@googlegroups.com`.
