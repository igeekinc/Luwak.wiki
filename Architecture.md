Luwak Architecture
==================

Luwak interfaces with the FUSE file system but rather than trying to mimic the FUSE library API, Luwak takes a more natural (IMHO) approach to presenting FUSE in Java.

![Luwak architecture diagram](https://raw.githubusercontent.com/igeekinc/Luwak/master/docs/graphics/FUSEArchitecture.png)

Implementing a FUSE Filesystem
==============================

Luwak provides two ways to implement a FUSE file system.

The FUSELowLevel interface directly maps to FUSE messages from the device.  If you want to do something a little tricky or you hate OO abstractions but your boss is making you use Java, this is the interface for you.  Have a party!  You may find [com.igeekinc.luwak.lowlevel.FUSELowLevelBase] (http://igeekinc.github.io/Luwak/javadoc/index.html?com/igeekinc/luwak/lowlevel/FUSELowLevelBase.html) a good starting point for your implementation.

The Luwak Inode interface (com.igeekinc.luwak.inode package) maps the file system objects that FUSE interacts with, such as volumes and inodes, into Java objects.

[[Luwak Inode]]