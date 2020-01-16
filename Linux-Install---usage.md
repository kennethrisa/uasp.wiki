## Dependency that needs to be installed:
```
# Debian/Ubuntu
sudo apt install jq -y

Centos 7
sudo yum -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

sudo yum install jq -y
```

## Download and install

## Usages:

```
./uasp.sh -i # Init, creates config.sh file, add your path to your plugins folder
./uasp.sh -c # It will only checks for updates, and if alerts is enabled in config.sh, it will notify
./uasp.sh -u # Updates plugins that has flag: autoupdate_plugin: true
./uasp.sh -v # Gets version
./uasp.sh --uasp-update # Download latest UASP from github, if version is newer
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