<html><head>
<meta http-equiv="content-type" content="text/html; charset=UTF-8">
 <title>build_conf</title>
 </head>
 <body>
 




<div>
<table>
 <tbody><tr>
 
 
 <td style="vertical-align:top; padding-left:5px">
 
 <div id="wikicontent">
 <div class="vt" id="wikimaincol">
 <h1><a name="Startup"></a>Startup<a href="#Startup" class="section_anchor"></a></h1><blockquote>This part is a quick start guide for setting up and running DECAF, the binary analysis platform based on <a href="http://wiki.qemu.org/Main_Page" rel="nofollow">QEMU</a>. It assumes that you have some familiarity with Linux. The instructions are based on the release of DECAF shown in the <a href="http://code.google.com/p/decaf-platform/source/checkout" rel="nofollow">svn</a> or the <a href="http://code.google.com/p/decaf-platform/downloads/detail?name=DECAF.tar.gz#makechanges" rel="nofollow">downloads page</a>,
 running on a Ubuntu 12.04 distribution of Linux. We intermix 
instructions with explanations about utilities to give an overview of 
how things work. 
</blockquote><p>    </p><h2><a name="1._Compile"></a>1. Compile<a href="#1._Compile" class="section_anchor"></a></h2><ol><li>DECAF
 is based on QEMU. It's useful to have a vanilla QEMU for testing and 
image development. Also, you need to install some stuff to compile 
qemu/decaf. </li><pre class="prettyprint">  sudo apt-get install qemu
  sudo apt-get build-dep qemu</pre><li>Before compile, you need to install the following libraries. </li><pre class="prettyprint">  # For the BFD library:
  sudo apt-get install binutils-dev
  # For the boost library:
  sudo apt-get install libboost-all-dev</pre><li>Configure&amp;Make </li><blockquote>DECAF
 has three basic settings-TCG tainting, VMI, TCG IR logging. You can 
enable/disable at the configuration step. By default, VMI is enabled and
 TCG tainting and TCG IR logging is disabled.  
<pre class="prettyprint">  #go to the root directory of DECAF's source folder.
  ./configure
  make</pre>Enable TCG tainting 
<pre class="prettyprint">  #go to the root directory of DECAF's source folder.
  ./configure --enable-tcg-taint
  make</pre>Enable TCG IR logging 
<pre class="prettyprint">  #go to the root directory of DECAF's source folder
  ./configure --enable-tcg-ir-log
  make</pre>Disable VMI.  
VMI is enabled by default. If you disable it, DECAF cannot retrieve 
os-level semantics although you have guest driver installed because we 
have removed the    support for guest driver(TEMU does VMI this way). 
<pre class="prettyprint">  #go to the root directory of DECAF's source folder.
  ./configure --disable-vmi
  make</pre></blockquote></ol><h2><a name="2._Create_a_new_VM"></a>2. Create a new VM<a href="#2._Create_a_new_VM" class="section_anchor"></a></h2><blockquote>While
 QEMU itself is compatible with almost any guest OS that runs on x86 
hardware, DECAF requires more knowledge about the OS to bridge the 
semantic gap and provide information about OS abstractions like 
processes. DECAF currently supports Windows XP, Windows 7 and Linux, in 
order to use our tool, user has to have a working qemu image of the 
operating system. As how to make a qemu image,please see <a href="http://people.gnome.org/%7Emarkmc/qcow-image-format.html" rel="nofollow">QCOW2 image Format</a>.  
</blockquote><blockquote>It's very slow to install an image using QEMU. 
You can try VirtualBox to create a QCOW format virtual disk and install 
OS image. QEMU/DECAF can directly load that QCOW image without any 
modifications. 
</blockquote><ol><li>If you have a vmdk image(used by vmware),you can convert it to qcow2 format by: </li><pre class="prettyprint">  qemu-img convert win2kpro.vmdk -O qcow win2kpro.img</pre><li>if you have a vdi image(used by virtualBox),yo can convert it to qcow2 format by: </li><pre class="prettyprint">  VBoxManage clonehd --format RAW img.vdi img.raw
  qemu-img convert -f raw ubuntu.img -O qcow2 ubuntu.qcow</pre><li>With 
the new VMI support, guest driver is no longer needed by DECAF.Image 
created from vmware/virtualbox may not work for the new VMI. SO it's 
better to create an image from install file or have vmware/virtualbox 
drivers uninstalled before converted to qemu image. If the VMI doesn't 
work, please see <a href="https://groups.google.com/forum/#%21topic/decaf-platform-discuss/SK6-HdMf6Dg" rel="nofollow">discussion</a>.  </li></ol><h2><a name="3._VMI_configuration_for_Linux"></a>3. VMI configuration for Linux<a href="#3._VMI_configuration_for_Linux" class="section_anchor"></a></h2><blockquote>The configuration is for Linux only. There is no extra configuration for Windows. 
</blockquote><ol><li>Compile and insert kernel module </li><blockquote>Copy procinfo.c and Makefile under <tt>[decaf_path]/shared/kernelinfo/procinfo_generic/</tt> into some directory in the guest OS. 
<pre class="prettyprint">  # in guest OS
  cd [path of procinfo.c and Makefile]
  make
  sudo insmod ./procinfo.ko
  # It's OK if you see "Operation not permitted" since this module only print some message.
  dmesg</pre></blockquote><li>Update procinfo.ini </li><blockquote>You will see something like this. 
<pre class="prettyprint">  [20451.579763] strName = 3.2.0-37-generic
  [20451.579764] init_task_addr  = 3246178336
  [20451.579765] init_task_size  = 3236
  ...
  [20451.579787] ti_task         = 0</pre>Remove the leading time and brackets. Copy the rest content into <tt>[decaf_path]/shared/kernelinfo/procinfo_generic/procinfo.ini</tt>. Add a new section for it. Increment info.total at the beginning of procinfo.ini.<br> 
e.g. 
<pre class="prettyprint">  [info]
  total = 7
  ...
  [7]
  strName = 3.2.0-37-generic
  init_task_addr  = 3246178336
  init_task_size  = 3236
  ...
  ti_task         = 0

  ;DON'T FORGET TO UPDATE info.total</pre></blockquote><li>Possible errors </li><ul><li>UTS_RELEASE is not defined or utsrelease.h cannot be found. Define UTS_RELEASE as a unique string by yourself. </li></ul><li>Configuration for shared library (optional) </li><blockquote>To
 hook library functions, you need to configure the offsets. For each 
guest OS, there is a library configuration file for it in <tt>[decaf_path]/shared/kernelinfo/procinfo_generic/lib_conf/]</tt>. The file name of the configuration file is <tt>[strName].ini</tt>.
 In a library configuration file, there is a section for each shared 
library file. In each section, there is a decaf_conf_libpath field for 
the shared library file name. decaf_conf_libpath is the file name, don't
 include any path. <br> <br> 
<b>decaf_conf_libpath = libc-2.13.so</b> <br> 
<span style="text-decoration: line-through">decaf_conf_libpath = /usr/lib/libc-2.13.so</span> <br> <br>
 
For each function, there is also a filed. The field name is the name of 
the function. The field value is the offset. The field name and value 
can be obtainted using the following command in guest OS. You may need 
to adjust the command according to your environment. 
<pre class="prettyprint">  objdump -T [path_of_shared_library_in_guest_OS] | awk '/\.text/ &amp;&amp; $6 !~ /\(.*\)/ {printf("%-30s= %d\n",$7,"0x"$1)}'</pre></blockquote></ol><h2><a name="4._Startup_the_Virtual_Machine"></a>4. Startup the Virtual Machine<a href="#4._Startup_the_Virtual_Machine" class="section_anchor"></a></h2><blockquote>Now you have get everything ready, the next step is to start the emulator and run the virtual machine. 
</blockquote><ol><li>Go to DECAF/trunk/i386-­softmmu </li><li>Run the following command </li><pre class="prettyprint">  ./qemu-­system­-i386 -­monitor stdio ­-m 512 ­-netdev user,id=mynet ­-device rtl8139,netdev=mynet “YOUR_IMAGE”</pre><li>If you want to use snapshot function, you can use ­snapshot option </li></ol><h2><a name="5._compile_and_load_plugins"></a>5. compile and load plugins<a href="#5._compile_and_load_plugins" class="section_anchor"></a></h2><blockquote>DECAF
 provides many interfaces to trace internal events of the guest 
operating system. You can write your analysis plugins using these 
interfaces. To learn how to write plugins, <a href="http://code.google.com/p/decaf-platform/downloads/detail?name=decaf_plugins.tar.gz#makechanges" rel="nofollow">plugin samples</a> is the best place to start with. Download <a href="http://code.google.com/p/decaf-platform/downloads/detail?name=decaf_plugins.tar.gz#makechanges" rel="nofollow">plugin samples</a>. Take callbacktests plugin as an example. 
</blockquote><ol><li>compile plugins </li><pre class="prettyprint">  cd ./callbacktests
  #set decaf location
  ./configure --decaf-path=root directory of decaf
  make</pre><li>load plugins </li><pre class="prettyprint">  #start virtual machine, change directory to (root directory of decaf)/i386-softmmu/
   ./qemu-­system­-i386 -­monitor stdio -­m 512 ­-netdev user,id=mynet -­device rtl8139,netdev=mynet “YOUR_IMAGE”
  #check available cmds
  help
  #load plugins
  load_plugin XXX/callbacktests/callbacktests.so</pre><li>trace program </li><pre class="prettyprint">  #trace a specific program
  do_callbacktests calc.exe
  #now you can start calc.exe in the guest operating system to see the results. </pre></ol><h2><a name="6._Troubleshooting"></a>6. Troubleshooting<a href="#6._Troubleshooting" class="section_anchor"></a></h2><blockquote>This
 section describes some problems users have experienced when using 
DECAF, along with the most common causes of these problems.If you have 
any other questions,please post them on <a href="http://groups.google.com/group/decaf-platform-discuss" rel="nofollow">Forum</a> 
</blockquote><ol><li><strong>After start Decaf, the terminal says " vnc server running on 127.0.0.1 7 5900" and there is no running guest os shown up.</strong> </li><ul><li>This is because SDL library is not properly installed. You just need to reinstall SDL. </li></ul><li><strong>When compile plugin, it can not find lcrypto.</strong> </li><ul><li>you need to make a link to lcrypto.xxx.so to lcrypto.so. If you can not find lcrypto.xxx.so library,just install ssh. </li></ul></ol><p>  </p>
 </div>
 </div>
 </td></tr><tr>
</tr></tbody></table>
 </div>



<script type="text/javascript" src="build_conf_files/dit_scripts.js"></script>



 


</body></html>