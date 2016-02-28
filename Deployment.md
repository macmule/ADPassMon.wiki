#Deploying ADPassMon

There are a few things to think of when deploying ADPassMon, below are some pointers.

## Application

ADPassMon itself is an Application, so is to be deployed via your tools as any other.

The recommended location is in /Applications/, but it's up to you where you put it. This guide will presume that ADPassMon is in /Applications/.

### GateKeeper

Before you deploy ADPassMon, you may wish to change the attributes so GateKeeper doesn't prompt.

This can be accomplished via the below, which should be run before packaging/deployment.

    xattr -d com.apple.quarantine /Applications/ADPassMon.app

### AutoPKG

There are a number of recipes available via AutoPKG, with some found at: https://github.com/autopkg/homebysix-recipes/tree/master/ADPassMon

These will remove the extended attributes given above & create a PKG for you to deploy.

## Launching ADPassMon

ADPassMon is an application that needs to run as the user, as such a LaunchAgent is the recommended method to launch the Application.

Below are two example LaunchAgents, these should be deployed to either /Library/LaunchAgents/ to launch the application for every user, or ~/Library/LaunchAgents/ & then placed in the home folders for specific users.

Amend the paths of the application as wanted & Label, & as always with LaunchAgents.. be mindful of the permissions on the files.

The owner should be root & the mode, 644.

### Standard LaunchAgent

The below will run ADPassMon at login, but the user can quit the application.

```
 <?xml version="1.0" encoding="UTF-8"?>
 <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
 <plist version="1.0">
 <dict>
 	<key>Label</key>
 	<string>org.pmbuko.ADPassMon</string>
 	<key>LimitLoadToSessionType</key>
 	<string>Aqua</string>
 	<key>Program</key>
 	<string>/Applications/ADPassMon.app/Contents/MacOS/ADPassMon</string>
 	<key>RunAtLoad</key>
 	<true/>
</dict>
</plist>
```

### Persistant LaunchAgent

The below again will run at login, but will stop the user from being able to quit the application.

```
 <?xml version="1.0" encoding="UTF-8"?>
 <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
 <plist version="1.0">
 <dict>
 	<key>Label</key>
 	<string>org.pmbuko.ADPassMon</string>
 	<key>LimitLoadToSessionType</key>
 	<string>Aqua</string>
 	<key>Program</key>
 	<string>/Applications/ADPassMon.app/Contents/MacOS/ADPassMon</string>
 	<key>RunAtLoad</key>
 	<true/>
 	<key>KeepAlive</key>
 	<true/>
</dict>
</plist>
```

## Preferences

When you first run ADPassMon, you'll get a few prompts, including the below. This also appears when no settings are set.

![prefs window](https://github.com/macmule/ADPassMon/wiki/images/prefs1.png)

It's recommended to set ADPassMon with the settings you wish to deploy to the client. Then take the plist & remove the below keys, (as they are user specific).

```
<key>menu_title</key>
<string></string>
<key>pwdSetDate</key>
<string></string>
<key>tooltip</key>
<string></string>
```

You can then deploy the applications preferences in a couple of ways.

## The Plist

The plist itself can be deployed to clients to either /Library/ or ~/Library/.

## Config Profile

The plist can be put through something like [MCXToProfile](https://github.com/timsutton/mcxToProfile), & then deployed at either a Computer or User level.