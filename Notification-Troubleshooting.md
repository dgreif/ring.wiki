This library leverages push notifications to receive real-time events from Ring. Some example events that use Push Notifications:

* Doorbell button pressed (aka `ding`)
* Camera motion detected
* Intercom button pressed

If you are not receiving these events, or they are only working sporadically, the steps below should help.

## Notifications never worked -- Verify connectivity
Push notifications are delivered via the Firebase Cloud Messaging (FCM) platform.  To receive messages this package must register with the service as a device, acquire credentials, and establish a connection to mtalk.google.com on TCP port 8554 and this connection must be maintained continuously.  Please make sure nothing is blocking access to this port, including things like DNS Ad-blockers, firewall IDS/IPS services, or any firewall rules.  FCM is a highly distributed service and we have also seen cases where various DNS configurations (for example use of DNS over HTTPS) has broken DNS based load balancing and returned FCM servers in incorrect regions which will cause connections to be refused.  Please validate that mtalk.google.com resolves to a valid, regional address.

## Notification were working, but stopped -- Force re-registration of push token with Ring

* Ensure you are on the latest version of the `homebridge-ring` or `ring-mqtt`
* Stop the plugin or addon so that there are no active connections to Ring
* In the official Ring App, go to the `Control Center`. This can be reached from the main menu, under the Account section. See [this article](https://support.ring.com/hc/en-us/articles/360038142272-Ring-Control-Center-Information) if you are having trouble finding it
* Click on `Authorized Client Devices`
* You will now see a list of authorized devices on your account. You can either click `Remove All Devices` (see details [below](#removing-all-devices)), or remove the individual devices associated with this library. The devices created by this library will be listed as `android` devices, with names like:
  * `homebridge-ring`
  * `ring-client-api`
  * `ring-mqtt-addon`
  * `Device name not found`
* Once you have removed all of the _extra_ devices, you will need to create a new refresh token. See [this article](https://github.com/dgreif/ring/wiki/Refresh-Tokens) for details
* Restart your homebridge server or whatever software is using this library
* Notifications should now be working 🤞 🚀 

## Removing _all_ devices

It's common that the list of devices is really long, which is what landed you on this page in the first place. To speed up the removal process, you can choose to remove _all_ devices with one click. The downside to this approach is that your _other_ devices, such as your phone/tablet/computer will be logged out as well. If you remove them, you will need to log back in on each of these devices as well. The vast majority of your settings will be untouched, but you will have to reconfigure settings related to notifications. Specifically, if you had turned off ding/motion notifications for a specific camera or device, these settings will get reset to "on" when you log in again. If you don't want to mess with perfecting your notification settings on these devices, your best bet is to remove the extra devices individually.

## Why does this happen?

Ring seems to have a limitation on the number of devices which can be registered to receive Push Notifications, so you will need to remove extra device logins from your account. While these _shouldn't_ pile up over time, there are cases where this library will cause a new device registration to be added each time it is started.