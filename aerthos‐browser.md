# aerthos-browser

_aka "`my-chromium-browser.bash`"_

One of the most useful parts of aerthOS is the popup that allows editing or cancellation of a URL request before it hits a browser.

It's just a [small bash script](https://github.com/aerth/aerthos/blob/master/config/includes.chroot/usr/local/bin/my-chromium-browser.bash) and [`.desktop`](https://github.com/aerth/aerthos/blob/master/config/includes.chroot/usr/share/applications/my-chromium-browser.desktop) file, which together with some xdg/configuration becomes the default browser for all links opened by programs in aerthOS.

Before opening the page, a popup asks whether you _**really**_ want to visit the page (in the selected browser). In the popup, the URL is editable. You can copy, paste, and modify the URL before opening it. Editing the URL in the popup WILL NOT switch to a different browser profile than the one in the titlebar parenthesis.

Test it out by running  `open https://wikipedia.org` which should open in `defaultbrowser` profile

Then, run `open https://github.com` which, by default should open in a special Github browser profile, separate from the default 
 browser profile.

![image](https://github.com/user-attachments/assets/a4bd93ea-811b-40dd-833e-5ed8cd965a3b)

# Customizing

The actual chrome profile configuration is manual. Recommended to set the Default profile up so it does not remember cache or cookies (but does remember history and bookmarks) by visiting chrome://settings/content/siteData and selecting 'Delete data sites have saved to your device when you close all windows'

Adding new cases for domain names is two parts (one before the `yad` box and one after the `yad` box)

See the 'github' example for adding more cases. ([step1](https://github.com/aerth/aerthos/blob/master/config/includes.chroot/usr/local/bin/my-chromium-browser.bash#L32)  [step2](https://github.com/aerth/aerthos/blob/master/config/includes.chroot/usr/local/bin/my-chromium-browser.bash#L76))

