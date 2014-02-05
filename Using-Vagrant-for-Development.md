[Vagrant](http://vagrantup.com) is a tool for managing virtual machines in the terminal.

## What is a virtual machine?

In the context of development, we use virtual machines to generate and run emulated computer systems within our operating system. For an example, we can use an application like [VirtualBox](https://www.virtualbox.org/) to create virtual systems running the operating system of our choosing within our normal local operating systems (like OSX if you're using a Mac).

## Why does it matter?

Virtual machines makes setting up your development environment much less painful. Because virtual machines are fully contained in a disk image, you don't have to worry about messing up your local operating system by deleting or moving things around by accident (especially helpful for those inexperienced in the terminal). On top of that, instead of having to jump through all the hoops of setting up development environments and configuration files from scratch, we can instead distribute virtual machine images that have all the software required for MakerSquare contained pre-installed and ready to go, so students can get to work faster on day 1.

## What is Vagrant?

Vagrant can be used to download, setup and manage virtual machines for the purpose of development. Instead of installing tools like Ruby, Node.js, etc., on your local machine, making changes that could potentially be hard to undo and hard to switch, we can instead create what Vagrant calls *boxes*. These boxes contain a disk image (in our case, an Ubuntu Linux system) that can come pre-installed with all the tools you'll need for day-to-day development. When you want to edit your files, you can (and should) still do this locally using tools like [Sublime Text](http://www.sublimetext.com/) and [Git](http://git-scm.com). However, when you want to do things like run `rake` tasks, start `rails server`, or use something like `pry` for experimentation, you'll run these after first connecting to your Vagrant machine in the terminal.

## How do we develop with Vagrant?  

After running through the [setup instructions here](https://github.com/makersquare/student-dev-box/wiki/Setting-up-your-dev-environment), you should be ready to use Vagrant for the first time. 

There are only a handful of commands you'll need to know to use Vagrant.

First, `vagrant up`.

Go ahead and run the following terminal commands:

```
cd ~/code/mks
vagrant up
```

This will take a few minutes to download the Vagrant box and unpack it locally.

After that, the command you'll need to use to connect to the Vagrant box living in your hard drive is `vagrant ssh`, so let's go ahead and use that now:

```
vagrant ssh
```

You should notice the terminal change slightly. This means you are now connected to the Vagrant box running on your virtual machine (you'll also notice it says its using Ubuntu 12.04 instead of whatever OS you are normally using). You can check that everything works correctly by running `ruby -v` and `rails -v` which should return 2.1.0 and 4.0.2 respectively.

The key feature of Vagrant is that your local copy of `~/code/mks` is also available on your Vagrant box at `/vagrant`. You can check it out by running `cd /vagrant` and using `ls` to see the files are the same. This makes it easy to edit files locally and share the contents with your Vagrant box, where you most likely will be running your applications.

When you're done checking out the Vagrant machine, you can use `exit` to go back to your normal terminal. When you find it time to poweroff the Vagrant machine, you can do this with `vagrant halt`. 

### Testing web-based applications in Vagrant

Your vagrant machine is tied to the ip address `10.10.10.10`. What this means is that, if you are to start a server in your vagrant machine that you would normally access using `localhost`, you'll instead access it with `10.10.10.10`. For example, if we were running a Rails server:

```
$ rails s
=> Booting WEBrick
=> Rails 4.0.2 application starting in development on http://0.0.0.0:3000
=> Run `rails server -h` for more startup options
=> Ctrl-C to shutdown server
[2014-02-05 17:40:17] INFO  WEBrick 1.3.1
[2014-02-05 17:40:17] INFO  ruby 2.1.0 (2013-12-25) [i686-linux]
[2014-02-05 17:40:17] INFO  WEBrick::HTTPServer#start: pid=3095 port=3000
```
Normally, we'd then go to our browser and navigate to `http://localhost:3000` to access our server. Since we're using a browser on our *local* machine but running our server in our *vagrant* machine, we need to instead navigate to `http://10.10.10.10:3000` to access our app, since our vagrant machine has the address `10.10.10.10`. If you were running a Sinatra app instead, and would normally use `http://localhost:4567` to access it, you'd instead use `http://10.10.10.10:4567` and so on. Basically, just replace `localhost` with `10.10.10.10` but keep your port (everything after the `:`) the same.