## OSX

#### OSX 10.9 Mavericks: Installing Developer Tools
You will need the XCode developer tools. To check if you already have them, open up your Terminal app  (it can be found in Applications/Utilities in the Finder menu at the top of the screen) and type `gcc` followed by hitting the `return` key on your keyboard. If you already have the developer tools installed, you will see `clang: error: no input files` and should skip ahead to the next section of this guide. If you don't already have the developer tools installed, you'll instead see `gcc: command not found` and should follow the instructions in this section.

If you got `command not found` when you typed `gcc` into your terminal prompt, you'll need to run the following command to install the Developer Tools:

```console
xcode-select --install
```

If running `xcode-select --install` fails for any reason, you can try going to [this site](https://developer.apple.com/downloads/index.action) and, after logging in with your Apple ID (it is the same as your iTunes or iPhone account if you have already have one of those) and filling in some information, you will be presented with a list of downloads for developers. In the search bar on the left hand side of the screen, type in "command line", hit enter, and then select the latest Command Line Tools for OSX Mavericks (at the time of this writing, the latest version is October 22, 2013).

If both of these methods of installing the Developer Tools fail to work, bring your computer to class the first day and one of the instructors can help you. 

After you have the Command Line Tools installed, open a terminal and type the following:

`gcc`

It should now prompt you to agree to the license agreement, type 'agree' and hit enter to continue.

Once you're done with this step, skip down to "Installing VirtualBox and Vagrant".

#### OSX 10.8 and earlier: Installing Developer Tools

**DISCLAIMER: This was only tested with Mountain Lion, unfortunately I did not have access to a machine running Lion or Snow Leopard. In theory these instructions should work for all three versions but don't fret if you can't get it working on your own, we can help you first day of class with any encountered issues. Feel free to email [mike@makersquare.com](mailto:mike@makersquare.com) about any problems encountered.**

First, you'll need the developer tools. You can download this at home by going to [this site](https://developer.apple.com/downloads/index.action) and, after logging in with your Apple ID and filling out the subsequent forms, you will be presented with a list of downloads for developers. In the search bar on the left hand side of the screen, type in "command line", hit enter, and then select the latest Command Line Tools for OSX Mountain Lion (at the time of this writing, the latest version is October 22, 2013) (replace Mountain Lion with Lion or Snow Leopard if you're using either of those two versions).

After you have the Command Line Tools installed, open a terminal and type the following:

`gcc`

It should prompt you to agree to the license agreement, type 'agree' and hit enter to continue.

If this method of installing the Developer Tools fail to work, bring your computer to class the first day and one of the instructors will be able to help you. 


#### Installing VirtualBox and Vagrant

Download and install VirtualBox from [this location](http://download.virtualbox.org/virtualbox/4.3.6/VirtualBox-4.3.6-91406-OSX.dmg).

Download and install Vagrant from [this location](https://dl.bintray.com/mitchellh/vagrant/Vagrant-1.4.3.dmg).


#### Installing Homebrew, Zsh and Oh-My-Zsh

Run this command in your terminal to install Homebrew (if you don't already have it installed, you can check by running the `brew` command in your terminal, if it says something like "command not found", you should be good to go):

```bash
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
```

Once that command finishes, run `brew doctor` and ensure that nothing comes up (if it does, either google and try to solve, or bring to class with you).

Follow this up by installing the latest version of Git, Zsh and Oh-My-Zsh:

```bash
brew install git
brew install zsh
curl -L https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh | sh
```

#### Installing Sublime Text 2, iTerm2, Google Chrome, SizeUp

* [Sublime Text 2](http://c758482.r82.cf2.rackcdn.com/Sublime%20Text%202.0.2.dmg) (Sublime Text 3 is in beta and has a few improvements but lacks some of the packages available to Sublime Text 2, go for that [here](http://c758482.r82.cf2.rackcdn.com/Sublime%20Text%20Build%203059.dmg), but at your own risk)
* [iTerm2](http://www.iterm2.com/downloads/beta/iTerm2-1_0_0_20140112.zip)
* [Google Chrome](https://dl.google.com/chrome/mac/stable/GGRO/googlechrome.dmg)
* [SizeUp](http://www.irradiatedsoftware.com/downloads/SizeUp.zip)

Once you open these files, you'll either be presented with a screen where you can drag the file into your Applications folder (like with Sublime Text or Chrome), but with the other two, you'll need to drag the file that is extracted and manually drag it to the Applications folder in the Finder. Feel free to get assistance from a classmate or an instructor if this doesn't make sense to you.

#### Downloading your configuration files (dotfiles)

```bash
curl -fsSL https://raw.github.com/makersquare/osx-dotfiles/master/dotfiles.sh | sh

git config --global user.name "Firstname Lastname"
git config --global user.email name@example.com
```

Lastly, you'll want to download [this font here](https://github.com/Lokaltog/powerline-fonts/raw/master/Meslo/Meslo%20LG%20M%20DZ%20Regular%20for%20Powerline.otf), browse to where you downloaded it and double click it, followed by tapping "install font". You'll then want to open up iTerm2 (in your applications folder) and go to the "iTerm" menu item at the top of the screen, click it, and open the "Preferences" window. Inside "Preferences", select "Profiles" at the top of the window, and then click the "Text" subheading. Where it says Regular Font and Non-ASCII Font, change both to "Meslo LG M DZ Regular for Powerline", size 14 (or whatever size you're comfortable with).

## Ubuntu x64

If you're using Ubuntu 13.04 or 13.10 run this command:

```console
sudo apt-get update
sudo apt-get install software-properties-common
```

If you're running Ubuntu 12.10 or earlier, run these commands:

```console
sudo apt-get update
sudo apt-get install python-software-properties
```

All versions of Ubuntu, run the following:

```
sudo add-apt-repository ppa:git-core/ppa-name
sudo apt-get install git-core
sudo apt-get install zsh
curl -L https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh | sh
sudo apt-get install nfs-common
git config --global user.name "Firstname Lastname"
git config --global user.email name@example.com
```

You'll need to install [VirtualBox](http://download.virtualbox.org/virtualbox/4.3.6/virtualbox-4.3_4.3.6-91406~Ubuntu~raring_amd64.deb) and [Vagrant](https://dl.bintray.com/mitchellh/vagrant/vagrant_1.4.3_x86_64.deb) as well.

You'll also need [Sublime Text](http://c758482.r82.cf2.rackcdn.com/Sublime%20Text%202.0.2%20x64.tar.bz2) and [Google Chrome](https://www.google.com/intl/en/chrome/browser/?platform=linux).

## Windows

Because certain tools are near-impossible to install on Windows machines, we will **NOT** be supporting computers with Windows in class. Your best option is to either buy a Mac, or, if you're more adventurous and consider yourself decently self-sufficient, dual-booting Linux (Ubuntu if you don't yet have a preference). If you want to dual-boot, you can [find some instructions here](https://help.ubuntu.com/community/WindowsDualBoot) but just beware that you will be on your own if things go awry since most of our instructors are not intimately familiar with dual-boot setups.