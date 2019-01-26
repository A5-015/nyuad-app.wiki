*This document assumes you are comfortable with RasPis, terminal commands, and will be using [DietPi](https://dietpi.com/) as the operating software for the RasPi.*

**Pre-Setup**

Download DietPi, [flash](https://www.balena.io/etcher/) onto microSD, and configure files as needed. Setup the pi (password, host-name, python 3 (python 2 dies on Jan 1st 2020) and pip, needed software, performance options, timezone, etc.). 
<br>`sudo apt-get install python3-pip`</br>

If for some reason you have both Python2 and Python3 installed, determine the version of 2 you have (eg. 2.7) and run the following commands: 
<br>`sudo apt-get remove python2.7`</br>
<br>`sudo apt-get autoremove`</br>

Quick Tip: get openSSH instead of the pre-installed DropBear, as the latter doesn't do so well with SSH File Transfer Protocol (SFTP) which we will use to communicate between your personal computer and Pepper(Pi).

**Setup**

Get [virtual environments](https://www.davidfischer.name/2010/04/why-you-should-be-using-pip-and-virtualenv/). Here's how to install it with pip:
<br>`pip install virtualenv`</br>

Setup a new virtual environment (on both your RasPi and personal computer) :
<br>`virtualenv bs4env`</br>
<br>`source bs4env/bin/activate`</br>
<br>`pip install --upgrade pip`</br>

Part of running a scraper (assuming you require Selenium to interact with Java elements on dynamic websites) headless on a Raspberry Pi requires one to have some sort of screen simulator and an efficient webdriver (eg. Firefox). It is possible to simulate the screen with [Xvfb](https://en.wikipedia.org/wiki/Xvfb):
<br>`sudo apt-get install xvfb`</br>

If you were running an older [Debian](https://www.debian.org/) image, then you would have had access to Iceweasel, which was the Linux equivalent of Firefox. However, that's not something to worry about anymore. Running the install for iceweasel simply installs [Firefox ESR](https://www.mozilla.org/en-US/firefox/organizations/), a stable Firefox release used for mass deployment. And, yep, [selenium supports Firefox ESR](https://www.seleniumhq.org/about/platforms.jsp)
<br>`sudo apt-get install iceweasel`</br>

Some dependencies 
<br>`sudo apt-get install libdbus-glib-1-2`</br>
<br>`sudo apt-get install libgtk2.0-0`</br>
<br>`sudo apt-get install libasound2`</br>
<br>`sudo apt-get install xauth`</br>

Install [PyVirtualDisplay](https://pypi.org/project/PyVirtualDisplay/), a wrapper for Xvfb, making it easier to work with your virtual display in python.
<br>`pip install pyvirtualdisplay`</br>

To leave the virtual environment you're working in: 
<br>`deactivate`</br>

On your personal computer, install FileZilla, a tool used to transfer files between two devices using SSH (make sure your RasPi has DropBear).

Intermission: Code (or find the code on the repository for) the scraper with BeautifulSoup and Selenium (install on both your computer and RasPi when you have bs4env activated) 
<br>`pip install beautifulsoup4`</br>
<br>`pip install selenium`</br>





