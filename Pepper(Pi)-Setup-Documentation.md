This document assumes you are comfortable with RasPis, terminal commands, and will be using [DietPi](https://dietpi.com/) as the operating software for the RasPi.

Download DietPi, [flash](https://www.balena.io/etcher/) onto microSD, and configure files as needed. Setup the pi (password, host-name, needed software, performance options, timezone, etc.)

Get pip, then get [virtual environments](https://www.davidfischer.name/2010/04/why-you-should-be-using-pip-and-virtualenv/). Setup a new virtual environment and download necessary dependencies or software.
<br>`virtualenv bs4env`</br>
<br>`source bs4env/bin/activate`</br>
<br>`pip install --upgrade pip`</br>

Part of running a scraper (assuming you require Selenium to interact with Java elements on dynamic websites) headless on a Raspberry Pi requires one to have some sort of screen simulator and an efficient webdriver (eg. Firefox). It is possible to simulate the screen with [Xvfb](https://en.wikipedia.org/wiki/Xvfb)
<br>`sudo apt-get install xvfb`</br>

If  were running an older [Debian](https://www.debian.org/) image, then you would have had access to Iceweasel, which was the Linux equivalent of Firefox. However, that's not something to worry about anymore. Running the install for iceweasel simply installs [Firefox ESR](https://www.mozilla.org/en-US/firefox/organizations/), a stable Firefox used for mass deployment. And, yep, [selenium supports Firefox ESR](
<br>`sudo apt-get install iceweasel`</br>

 


