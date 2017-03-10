### api documentation

http://www.protractortest.org/#/api

### npm local install and usage

In a terminal window:
~~~~
npm install protractor --save-dev
./node_modules/protractor/bin/webdriver-manager update
./node_modules/protractor/bin/webdriver-manager start
~~~~

In a new terminal window:
~~~~
./node_modules/protractor/bin/protractor conf.js
~~~~

### testing in headless mode

as root:

~~~~
yum install xorg-x11-server-Xvfb
~~~~

then launch protractor webdriver as:

~~~~
xvfb-run ./node_modules/protractor/bin/webdriver-manager start
~~~~