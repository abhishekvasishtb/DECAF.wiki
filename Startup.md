Startup[](#Startup)
===================

> This part is a quick start guide for setting up and running DECAF, the binary analysis platform based on [QEMU](http://wiki.qemu.org/Main_Page). It assumes that you have some familiarity with Linux. The instructions are based on the release of DECAF shown in the [svn](http://code.google.com/p/decaf-platform/source/checkout) or the [downloads page](http://code.google.com/p/decaf-platform/downloads/detail?name=DECAF.tar.gz#makechanges), running on a Ubuntu 12.04 distribution of Linux. We intermix instructions with explanations about utilities to give an overview of how things work.

1. Compile[](#1._Compile)
-------------------------

1.  DECAF is based on QEMU. It's useful to have a vanilla QEMU for testing and image development. Also, you need to install some stuff to compile qemu/decaf.
2.  Before compile, you need to install the following libraries.
3.  Configure&Make

2. Create a new VM[](#2._Create_a_new_VM)
-----------------------------------------

> While QEMU itself is compatible with almost any guest OS that runs on x86 hardware, DECAF requires more knowledge about the OS to bridge the semantic gap and provide information about OS abstractions like processes. DECAF currently supports Windows XP, Windows 7 and Linux, in order to use our tool, user has to have a working qemu image of the operating system. As how to make a qemu image,please see [QCOW2 image Format](http://people.gnome.org/%7Emarkmc/qcow-image-format.html).

> It's very slow to install an image using QEMU. You can try VirtualBox to create a QCOW format virtual disk and install OS image. QEMU/DECAF can directly load that QCOW image without any modifications.

1.  If you have a vmdk image(used by vmware),you can convert it to qcow2 format by:
2.  if you have a vdi image(used by virtualBox),yo can convert it to qcow2 format by:
3.  With the new VMI support, guest driver is no longer needed by DECAF.Image created from vmware/virtualbox may not work for the new VMI. SO it's better to create an image from install file or have vmware/virtualbox drivers uninstalled before converted to qemu image. If the VMI doesn't work, please see [discussion](https://groups.google.com/forum/#%21topic/decaf-platform-discuss/SK6-HdMf6Dg).

3. VMI configuration for Linux[](#3._VMI_configuration_for_Linux)
-----------------------------------------------------------------

> The configuration is for Linux only. There is no extra configuration for Windows.

Compile and insert kernel module

> Copy procinfo.c and Makefile under `[decaf_path]/shared/kernelinfo/procinfo_generic/` into some directory in the guest OS.
>
> ``` {.prettyprint}
>   # in guest OS
>   cd [path of procinfo.c and Makefile]
>   make
>   sudo insmod ./procinfo.ko
>   # It's OK if you see "Operation not permitted" since this module only print some message.
>   dmesg
> ```

Update procinfo.ini

> You will see something like this.
>
> ``` {.prettyprint}
>   [20451.579763] strName = 3.2.0-37-generic
>   [20451.579764] init_task_addr  = 3246178336
>   [20451.579765] init_task_size  = 3236
>   ...
>   [20451.579787] ti_task         = 0
> ```
>
> Remove the leading time and brackets. Copy the rest content into `[decaf_path]/shared/kernelinfo/procinfo_generic/procinfo.ini`. Add a new section for it. Increment info.total at the beginning of procinfo.ini.
>  e.g.
>
> ``` {.prettyprint}
>   [info]
>   total = 7
>   ...
>   [7]
>   strName = 3.2.0-37-generic
>   init_task_addr  = 3246178336
>   init_task_size  = 3236
>   ...
>   ti_task         = 0
>
>   ;DON'T FORGET TO UPDATE info.total
> ```

Possible errors

-   UTS\_RELEASE is not defined or utsrelease.h cannot be found. Define UTS\_RELEASE as a unique string by yourself.

Configuration for shared library (optional)

> To hook library functions, you need to configure the offsets. For each guest OS, there is a library configuration file for it in `[decaf_path]/shared/kernelinfo/procinfo_generic/lib_conf/]`. The file name of the configuration file is `[strName].ini`. In a library configuration file, there is a section for each shared library file. In each section, there is a decaf\_conf\_libpath field for the shared library file name. decaf\_conf\_libpath is the file name, don't include any path.
>  **decaf\_conf\_libpath = libc-2.13.so**
>  decaf\_conf\_libpath = /usr/lib/libc-2.13.so
>  For each function, there is also a filed. The field name is the name of the function. The field value is the offset. The field name and value can be obtainted using the following command in guest OS. You may need to adjust the command according to your environment.
>
> ``` {.prettyprint}
>   objdump -T [path_of_shared_library_in_guest_OS] | awk '/\.text/ && $6 !~ /\(.*\)/ {printf("%-30s= %d\n",$7,"0x"$1)}'
> ```

4. Startup the Virtual Machine[](#4._Startup_the_Virtual_Machine)
-----------------------------------------------------------------

> Now you have get everything ready, the next step is to start the emulator and run the virtual machine.

1.  Go to DECAF/trunk/i386-­softmmu
2.  Run the following command
3.  If you want to use snapshot function, you can use ­snapshot option

5. compile and load plugins[](#5._compile_and_load_plugins)
-----------------------------------------------------------

> DECAF provides many interfaces to trace internal events of the guest operating system. You can write your analysis plugins using these interfaces. To learn how to write plugins, [plugin samples](http://code.google.com/p/decaf-platform/downloads/detail?name=decaf_plugins.tar.gz#makechanges) is the best place to start with. Download [plugin samples](http://code.google.com/p/decaf-platform/downloads/detail?name=decaf_plugins.tar.gz#makechanges). Take callbacktests plugin as an example.

1.  compile plugins
2.  load plugins
3.  trace program

6. Troubleshooting[](#6._Troubleshooting)
-----------------------------------------

> This section describes some problems users have experienced when using DECAF, along with the most common causes of these problems.If you have any other questions,please post them on [Forum](http://groups.google.com/group/decaf-platform-discuss)

**After start Decaf, the terminal says " vnc server running on 127.0.0.1 7 5900" and there is no running guest os shown up.**

-   This is because SDL library is not properly installed. You just need to reinstall SDL.

**When compile plugin, it can not find lcrypto.**

-   you need to make a link to lcrypto.xxx.so to lcrypto.so. If you can not find lcrypto.xxx.so library,just install ssh.

