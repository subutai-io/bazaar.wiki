# 1. Introduction
In this installation guide we have included general information about EZ-Desktop and
installation scenarios.
### 1.1 Purpose of Subutai EZ-Desktop
Subutai users may have desktop applications running on Subutai containers. For this users,
Subutai providing easy desktop (EZ-Desktop) feature and desktop templates.
### 1.2 What is EZ-Desktop
EZ-Desktop is a remote desktop solution provided by Subutai, where users can easily get access
into the graphical user interface of desktop applications running on Subutai containers.
# 2. Installation plan
The following is a guide to install the Subutai EZ-Desktop. Before starting installation, please
review if you have Subutai Bazaar account and Subutai peer (if you do not have, you may rent)
with latest version.
### 2.1 Preparing to install components
List of required Subutai components:

**- Subutai peer (version 6.3.0 or latest)**

**- Subutai E2E Plugin (version 4.1.0 or latest)**
 *  More info: Search for Subutai E2E Plugin from Chrome webstore or Safari Extensions Gallery. For manual installation: https://github.com/subutai-io/browsers/releases

**- Subutai Tray (version 6.5.0 or latest)**
 *  More info: https://subutai.io/install/index.html, Install the Subutai OS Tray Application part
List of required other components:

**- X2Go Client**
 *  How to install based on your OS: https://wiki.x2go.org/doku.php/doc:installation:x2goclient
 *  Windows direct download link: https://code.x2go.org/releases/binary-win32/x2goclient/releases/4.1.0.0-2017.03.11/x2goclient-4.1.0.0-2017.03.11-setup.exe
 *  OS X download link: http://code.x2go.org/releases/binary-macosx/x2goclient
 *  Linux users please follow above x2go wiki link
 *  After installation you don’t need to open or user it, it will be used by Subutai Tray.
### 2.2 Installation
1. Open Subutai Bazaar https://bazaar.subutai.io and create environment with any template with
suffix ****-desktop, please use LARGE or HUGE size for this container
2. After successfully environment creation, add your SSH key via:
* Subutai Tray → SSH-keys management → select your key(s) and environment then
click Deploy Key(s) button.
* Subutai Bazaar → Goto environment details page → SSH Keys tab → click Add SSH
Key button and select your computer public ssh key
3. After successfully adding SSH key, goto Subutai Tray → Environments → select your
environment, now you should see environment containers list with SSH and DESKTOP
buttons. If buttons are disabled, please wait until success network connection and
buttons will be automatically enabled.
4. If buttons are enabled, Click DESKTOP button and wait until X2Go client automatically
opens. For Linux users, it may ask for signing to use ssh key.
Same action can be performed via Subutai Bazaar: Goto Subutai Bazaar environment details
page → Containers tab → from list of containers you will see EZ-Desktop button on the
right side. For this operation you will need Subutai E2E plugin on your browser.
5. That’s all!
Now you have your own desktop computer somewhere in the Cloud :)