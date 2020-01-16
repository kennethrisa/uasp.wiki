## Dependency that needs to be installed:
```
# Debian/Ubuntu
sudo apt install jq -y

Centos 7
sudo yum -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

sudo yum install jq -y
```

## Download and install

```
# Download and set correct permission
curl -sSL https://raw.githubusercontent.com/kennethrisa/uasp/master/src/uasp.sh --output uasp.sh && chmod 700 uasp.sh

./uasp.sh -i
# Edit config.sh and add your path to plugins_dir="" to your plugin folder

# Check your plugins
./uasp.sh -c

# After it has finish check, nano plugins.json and you can set/see what plugin you want or don't want to autoupdate.
nano plugins.json

# When you running first time, it will say version on the latest on, this is for, the script does not know which version your plugin are on, it just checks checksum if its a newer one.
```
## Usages:

On first run, it will only add the plugins to the list, run it again to with -c to check discord alert.

```
./uasp.sh -i # Init, creates config.sh file, add your path to your plugins folder
./uasp.sh -c # It will only checks for updates, and if alerts is enabled in config.sh, it will notify
./uasp.sh -u # Updates plugins that has flag: autoupdate_plugin: true
./uasp.sh -v # Gets version
./uasp.sh --uasp-update # Download latest UASP from github, if version is newer

If you add a new plugin after it has run, it will auto add it to the list, but every first time it finds it, it will only add it, and never update.
So, if you have never run the script, and you have -u flag, you will have to run the command again, and then it will update plugins if it finds any newer version.
It has also a slight delay on 5 sec on every plugin, this is due to not being rate limit, so if you have alots of plugin, it might take a few min.
```

## config.sh
```
plugins_dir="/home/rust/serverfiles/oxide/plugins"
tmp_dir="tmp"
plugins_file="plugins.json"
plugins_file_tmp="tmp_plugins.json"
plugins_file_outdated="outdated_plugins.txt"
autoupdate_plugin=true # Needs to be true or false
discord_webhook_url="https://discordapp.com/api/webhooks/" # Discord webhook url
enable_alerts=false # true or false. Needs to be true to enable notification to discord
```

## example plugins.json list
Here you can see plugin the different for a plugin that exist on Umod and one that does not

If you have a custom plugin that has the same name as one of Umod, set flag: is_umod to false
```
[
  {
    "plugin": "NTeleportation.cs",
    "autoupdate_plugin": true,
    "is_umod": true,
    "version": "1.0.77",
    "checksum": "a7ffb374840e36d15ff12b67b99be4f406981dc1",
    "current_checksum": "a7ffb374840e36d15ff12b67b99be4f406981dc1",
    "is_latest": false,
    "updated_at_atom": "2020-01-16T19:13:10Z"
  },
  {
    "plugin": "adminTest.cs",
    "is_umod": false
  }
]
```

## Crontab example
```
# Run every full hour
# Only checks for updates / notify if alert is enabled
0 * * * * /bin/bash /home/rust/script/uasp.sh -c

# Run every full hour and auto updates plugins
0 * * * * /bin/bash /home/rust/script/uasp.sh -u