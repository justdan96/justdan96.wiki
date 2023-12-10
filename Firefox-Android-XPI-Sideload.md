# Firefox Android XPI Sideload

**Last Updated: 2023-12-10**

## Context

Firefox for Android, and the forks of it such as Fenned F-Droid, don't allow you to install XPI files. This is kind of annoying when you are a fan of, for example, [Bypass Paywalls Clean](https://gitlab.com/magnolia1234/bypass-paywalls-firefox-clean). There have been various hacks created over the years to try to bypass this, such as [this post](https://xdaforums.com/t/guide-install-any-xpi-extension-in-firefox-android-root.4591013/). Most of these seem to involve gaining root on your device or changing the Firefox APK in some way.

## Method Abstract

This new method of sideloading XPIs is something that I have thought about for a little while. Basically Firefox Nightly or Fennec can be configured to query a custom Addons.Mozilla.Org Collection for which addons to install through the Addon Manager. If I could figure out what that API looked like I might be able to inject my own payload, which I could use to install an XPI that isn't available on Addons.Mozilla.Org.

## Method Instructions

Prerequisites:
* `mitmweb` installed
* Firefox Nightly or Fennec F-Droid installed

The steps below assume Fennec is being used and the XPI being installed is Bypass Paywalls Clean.

Steps:
1. Open Fennec -> Settings -> About -> click on the logo until a notification appears to say the Debug menu is enabled.
2. Still in Fennec -> Settings -> Secret Settings -> toggle the "Use third party CA certificates" setting to ON.
3. Still in Fennec -> Settings -> Custom Add-on collection -> Set one you want to use, such as this one used by Iceraven:
```
16201230
What-I-want-on-Fenix
```
4. Craft a JSON file like the below, changing version, GUID, name, etc to fit your XPI:
```
{
    "page_size": 50,
    "page_count": 1,
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "addon": {
                "authors": [],
                "categories": null,
                "created": "2001-01-01T00:00:00Z",
                "current_version": {
                    "version": "3.4.5.0",
                    "files": [
                        {
                            "id": 1,
                            "url": "https://gitlab.com/magnolia1234/bpc-uploads/-/raw/master/bypass_paywalls_clean-3.4.5.0-custom.xpi",
                            "permissions": [
                                "cookies",
                                "storage",
                                "activeTab",
                                "webRequest",
                                "webRequestBlocking",
                                "*://*/*"
                            ]
                        }
                    ]
                },
                "description": {},
                "guid": "magnolia_limited_permissions@12.34",
                "icon_url": null,
                "last_updated": "2023-01-01T11:00:00Z",
                "name": "Bypass Paywalls Clean (c)",
                "ratings": null,
                "summary": {},
                "url": null
            },
            "notes": null
        }
    ]
}
```
5. Use a command like the below to start `mitmweb` on a local IP address mapping any requests to `services.addons.mozilla.org` to the JSON file we created previously:
```
mitmweb --listen-host 192.168.100.123 --map-local '|services.addons.mozilla.org|/home/me/bpc.json'
```
6. Open your Android WiFi settings and add a proxy server using the details of the `mitmproxy` server started above, for example:
```
Proxy server address: 192.168.100.123
Proxy server port: 8080
```
7. Open Fennec and browse to `mitm.it`. Follow the instructions to install the CA certificate.
8. Still in Fennec -> Settings -> Add-ons
9. You should see only one entry in the collection, in our example for Bypass Paywalls Clean. Click the "+" icon next to it to install the XPI.
10. In Fennec disable third party CA certificates, in Android remove the proxy settings and then close `mitmproxy`
