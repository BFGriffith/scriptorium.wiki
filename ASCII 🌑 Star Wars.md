## Star Wars Episode Ⅳ **A New Hope**
* `telnet towel.blinkenlights.nl`
---
### Installing Telnet in MacOS with Homebrew
> By far the simplest option is for Mac users to install Telnet through Homebrew. Of course this means you will need to [install Homebrew on the Mac](https://osxdaily.com/2018/03/07/how-install-homebrew-mac-os/) first, but if you’re advanced user that spends time in the command line you’ll likely appreciate having Homebrew for other reasons, obviously.

* [install Homebrew on Mac OS](https://osxdaily.com/2018/03/07/how-install-homebrew-mac-os/) if you haven’t done so already – if you already have Homebrew skip this step
> /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

* Use Homebrew to install telnet with the following command:
  - brew install telnet

* Hit Return／Enter＆let Homebrew download＆install Telnet to the Mac
* When installation has complete, you can run Telnet as usual:
  - **`telnet` server-or-ip-address**
* One simple way to test that Telnet is working properly after installation is to connect to the goofy [Star Wars telnet server](https://osxdaily.com/2009/12/18/watch-star-wars-episode-iv-a-new-hope-in-ascii-via-telnet/), which plays Star Wars in ASCII art:
  - `telnet towel.blinkenlights.nl`
* You’ll know Telnet is working when you are greeted by Star Wars rendered in ASCII characters (and yes seriously, it’s the full movie).
  - https://osxdaily.com/2018/07/18/get-telnet-macos/