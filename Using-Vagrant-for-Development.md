[Vagrant](http://vagrantup.com) is a tool for managing virtual machines in the terminal.

## What is a virtual machine?

In the context of development, we use virtual machines to generate and run emulated computer systems within our operating system. For an example, we can use an application like [VirtualBox](https://www.virtualbox.org/) to create virtual systems running the operating system of our choosing within our normal local operating systems (like OSX if you're using a Mac).

## Why does it matter?

Virtual machines makes setting up your development environment much less painful. Because virtual machines are fully contained in a disk image, you don't have to worry about messing up your local operating system by deleting or moving things around by accident (especially helpful for those inexperienced in the terminal). On top of that, instead of having to jump through all the hoops of setting up development environments and configuration files from scratch, we can instead distribute virtual machine images that have all the software required for MakerSquare contained pre-installed and ready to go, so students can get to work faster on day 1.

## What is Vagrant?

Vagrant can be used to download, setup and manage virtual machines for the purpose of development. Instead of installing tools like Ruby, Node.js, etc., on your local machine, making changes that could potentially be hard to undo and hard to switch, we can instead create what Vagrant calls *boxes*. These boxes contain a disk image (in our case, an Ubuntu Linux system) that can come pre-installed with all the tools you'll need for day-to-day development. When you want to edit your files, you can (and should) still do this locally using tools like [Sublime Text](http://www.sublimetext.com/) and [Git](http://git-scm.com). However, when you want to do things like run `rake` tasks, start `rails server`, or use something like `pry` for experimentation, you'll run these after first connecting to your Vagrant machine in the terminal.

## How do we develop with Vagrant?  

After running through the [setup instructions here](https://github.com/makersquare/student-dev-box/wiki/Setting-up-your-dev-environment), you should be ready to use Vagrant for the first time. 

TODO: Finish steps on how to use Vagrant here