With the adoption of my fork [4poc/rbot](https://github.com/4poc/rbot) (fork branch) a few noteworthy things have changed:

* Dropped support for ruby <= _1.8.3_, now requires at least ruby >= _1.9.3_.
* Removes broken/outdated plugins.
* Removes DRb remote interface (DRuby interface) due to security concerns.
* Introduces a new [[web service|Develop:WebService]].
* **Registry:** Dropped support for ruby-BDB (bdb is supported through DBM).
* **Registry:** Refactored adapters and introduces DBM, daybreak and sqlite as alternatives.
* **Registry:** New standalone backup/restore script for registry databases helps with migration and backups.
* **Registry:** The registry folder now has a postfix based on the adapter used: `~/.rbot/registry_<FORMAT>`.

## Migration Guide

* Make sure to fulfill its dependencies, see [[the install guide|InstallGuide]] for help.
* Stop any running rbot.
* Fetch the latest version of rbot into a new directory:

```
git clone git://github.com/ruby-rbot/rbot.git rbot_new/
```

* Backup the profile data directory: `cp -R ~/.rbot ~/.rbot_backup`
* Migrate the database registry using the new `rbotdb` command:

    % ruby(1.8) ~/rbot_new/bin/rbotdb backup -t bdb -p ~/.rbot
    [...]
    Written registry to ./backup_2014-03-06_133203.rbot
    % ruby(1.9) ~/rbot_new/bin/rbotdb restore -t tc -f ./backup_2014-03-06_133203.rbot
    [...]
    Restore successful!

You should run the backup command in the original environment, so if you run your bot in _1.8.7_ with BDB and want to migrate to the latest version, first create a backup file using the `rbotdb` utility within this environment. Then switch to the new environment (with ruby 2.1.1 and tokyocabinet installed for instance) and restore with `rbotdb restore`.

* Run Rbot as usual using `cd ~/rbot_new; ruby launch_here.rb`

Consult [[registry|Registry]] for a more detailed explanation of rbots database adapters.