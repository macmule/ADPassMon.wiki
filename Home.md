# Getting Started with ADPassMon #

## Overview ##
ADPassMon is a small menu bar application that shows the number of days remaining until your Active Directory password expires. ADPassMon features:

* support for Mac OS X 10.8 through 10.11
* optional Notification Center notifications with adjustable warning period
* integrated Kerberos ticket renewal
* Keychain password synchronization
* Change Password menu item, with optional password requirements reminder
* offline functionality via cached expiry information
* MCX support for ease of administration
This software is released under the [MIT license](./License).

## Why ADPassMon? ##
Most Active Directory sites require users to change their passwords at regular intervals – such as every 30, 60, 90, or 180 days. Unless you write your password expiration date on a calendar or set some other sort of reminder, it’s possible that your password will expire before you’ve had a chance to change it.

Mac OS X’s AD integration does a decent job mitigating this issue. Since Mac OS 10.4, users with impending password expirations will be notified when they log in. If their password is set to expire within 24 hours, they will be forced to change their password before being allowed to log in. Administrators can adjust how long before password expiration to start showing these login screen warnings, but this is not a foolproof solution. If users don’t regularly log out of their computers, they might go weeks without visiting the login screen, completely missing the warning period.

ADPassMon was designed to keep users informed about upcoming password expirations regardless of their computer use habits.

## Details ##
**ADPassMon**, short for Active Directory Password Monitor, places an item in the menu bar that shows the number of days remaining until the password expires, simply and unobtrusively. Here it is on the left.
