# How to fix RCS Endless "Connecting" Error on GrapheneOS

This is a simple guide on how to restore RCS capabilities to at least Pixel 6 Pro on GrapheneOS.

The fact that this fix works shows that RCS connectivity was likely broken by Google and not by GrapheneOS updates.

Hopefully the issue is resolved permanently, soon.

In short, the fix is to uninstall Google Messages, install an old version from 2024, grant Play Services all permissions, restart, enable RCS, restart, and then update from Google Play and revoke extra perms. Detailed instructions are below.

Note that this process IS VULNERABLE TO ATTACK. It is possible for attackers to do man in the middle attacks and serve fake APKs. This is highly unlikely, but still possible. Do not do this process if you have sensitive data that you must not leak. Again it is extremely unlikely for an attack to happen by this vector, but it is still possible. If security is of the utmost concern, wait for an official fix. Proceed with caution. 

##### PROCESS:
1. Uninstall Google Messages (if this isn't the first time, click the 3 dots and click uninstall for all users)
2. Install Aurora Store (optional)
3. Install Google Messages MANUALLY with code 242499063, or from APKMirror, 20241215_00_RC00 (you could just download the APK and keep it, rather than reconnecting to Aurora store every time you might do this).
4. Go to settings and ensure that Google Play Services and Messages both have Phone and SMS permission. Don't change the default SMS app yet.
5. Restart the phone.
6. Open the app. Set as default SMS app. RCS should work appropriately on these old versions. Confirm it is enabled.
7. Restart the phone again. Ensure it connects. It should be fast. Mine said "This device isn't compatible" for a few seconds.
8. Once you confirm it connects and works, attempt to update the app from Google Play Store. It will say something along the lines of it "being managed by another store". Click the appropriate update button so Play takes control. However, this does not work for me, or others. If it fails to update, do the following:
	1. **CREATE A NEW USER PROFILE** and click install available apps, and install Play Store, Play Services, and Google Messages (and your VPN)
	2. **SWITCH TO THE NEW USER PROFILE** and log in to Google Play. Do not open Messages on this profile.
	3. Open Google Play Store, and go to the Google Messages page and click update. 
	4. After the update, switch back to the main user profile and ensure that Google Messages is controlled by Google Play (it should say open instead of install or update)
	5. Keep the alternate user profile for when RCS inevitably breaks again. You will have to add Google Messages back to it when you reinstall the old version (i.e. "Install available apps" under "Manage Users").
9. Keep the following Play Services and Messages permissions: network, SMS, phone, notifications, contacts/contacts scopes, and storage scopes.
