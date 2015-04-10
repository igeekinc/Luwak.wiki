Luwak Inode Interface
=====================

The Luwak Inode Interface allows you to implement a FUSE file system with Java objects mapped to the FUSE and kernel abstractions.  Luwak takes care of marshaling/unpacking messages to/from the kernel interface and thread dispatching.

At a minimum, you will need to implement four classes:

[FUSEVolume] (http://igeekinc.github.io/Luwak/javadoc/index.html?com/igeekinc/luwak/inode/FUSEVolume.html) The FUSEVolume handles volume commands such as retrieving the root and, optionally, retrieving inodes by inode number.  

[FUSEInode] (http://igeekinc.github.io/Luwak/javadoc/index.html?com/igeekinc/luwak/inode/FUSEInode.html)
FUSEInode implements the majority of FUSE functionality, with the exception of file and directory I/O.  Lookup of children, creation of files and directories, attributes and extended attributes are handled here.

[FUSEHandleManager] (http://igeekinc.github.io/Luwak/javadoc/index.html?com/igeekinc/luwak/util/FUSEHandleManager.html) FUSEHandleManager manages FUSE handles for directories and files.  A FUSE handle is a long (64 bit) number that maps to a resource.  You can keep all of the resources in memory at all times or you can flush them as necessary as long as you can recreate them using the handle.  At a minimum, your implementation of FUSEHandleManager needs to allocate the correct classes for your FUSEFileHandle and FUSEDirectoryHandles.

[FUSEFileHandle] (http://igeekinc.github.io/Luwak/javadoc/index.html?com/igeekinc/luwak/util/FUSEFileHandle.html)
FUSEFileHandle is used for I/O to a file.

[FUSEDirHandle] (http://igeekinc.github.io/Luwak/javadoc/index.html?com/igeekinc/luwak/util/FUSEDirHandle.html)
FUSEDirHandle is used for I/O to a directory

You will probably want to implement

[FUSEInodeManager] (http://igeekinc.github.io/Luwak/javadoc/index.html?com/igeekinc/luwak/inode/FUSEInodeManager.html)
FUSEInodeManager manages the cache of inodes.  The basic implementation keeps all inodes in memory and retrievable by 64-bit inode number