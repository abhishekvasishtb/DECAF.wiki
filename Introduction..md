<html><head>
<meta http-equiv="content-type" content="text/html; charset=UTF-8">
 <title>DECAF</title>
 </head>
 <body>
 




<div>
<table>
 <tbody><tr>
 
 
 <td style="vertical-align:top; padding-left:5px">
 
 <div id="wikicontent">
 <div class="vt" id="wikimaincol">
 <h1><a name="1._Introduction"></a>1. Introduction<a href="#1._Introduction" class="section_anchor"></a></h1><p>DECAF(Dynamic
 Executable Code Analysis Framework) is the successor to the binary 
analysis techniques developed for TEMU ( dynamic analysis component of <a href="http://bitblaze.cs.berkeley.edu/" rel="nofollow">BitBlaze</a> ) as part of <a href="http://lcs.syr.edu/faculty/yin/" rel="nofollow">Heng Yin</a>'s work on <a href="http://bitblaze.cs.berkeley.edu/" rel="nofollow">BitBlaze</a> project headed up by <a href="http://www.cs.berkeley.edu/%7Edawnsong/" rel="nofollow">Dawn Song</a>. DECAF builds upon TEMU. We appreciate all that worked with us on that project. </p><p><img src="DECAF_files/overall_decaf.jpg"> </p><p><strong>Fig 1  the overall architecture of DECAF</strong> </p><p>Fig
 1 illustrates  the overall architecture of DECAF. DECAF is a 
platform-agnostic whole-system dynamic binary analysis framework.  It 
provides the following key features.  </p><h2><a name="Right-on-Time_Virtual_Machine_Introspection"></a>Right-on-Time Virtual Machine Introspection<a href="#Right-on-Time_Virtual_Machine_Introspection" class="section_anchor"></a></h2><p>
     		 	 	 							 Different with TEMU, DECAF doesn’t use guest driver 
to retrieve os-level semantics. The VMI component of DECAF is able to 
reconstruct a fresh OS-level view of the virtual machine, including 
processes, threads, code modules, and symbols to support binary 
analysis. Further, in order to support multiple architectures and 
operating systems, it follows as a platform-agnostic design. The 
workflow for extracting OS-level semantic information is common across 
multiple architectures and operating systems. The only platform- 
specific handling lies in what kernel data structures and what fields to
 extract information from.  				 			 </p><h2><a name="Support_for_Multiple_Platforms"></a>Support for Multiple Platforms<a href="#Support_for_Multiple_Platforms" class="section_anchor"></a></h2><p>
		 	 	  						 Ideally, we would like to have the same analysis code 
(with minimum platform-specific code) to work for different CPU 
architectures (e.g, x86 and ARM) and different operating systems (e.g., 
Windows and Linux). It requires that the analysis framework hide the 
architecture and operating system specific details from the analysis 
plugins. Further, to make the analysis framework itself maintainable and
 extensible to new architectures and operat-ing systems, the 
platform-specific code within the framework should also be minimized. 
DECAF can provide support for both multiple architectures and multiple 
operating systems. Currently, DECAF <strong>supports 32 bit Windows xp/Windows 7/linux   and X86/arm</strong>.	 </p><h2><a name="Precise_and_Lossless_Tainting"></a>Precise and Lossless Tainting<a href="#Precise_and_Lossless_Tainting" class="section_anchor"></a></h2><p>
	 					 DECAF ensures precise tainting by maintaining bit-level 
precision for CPU registers and memory, and inlining precise tainting 
rules in the translated code blocks. Thus, the taint status for each CPU
 register and memory location is processed and updated synchronously 
during the code execution of the virtual machine. The propagation of 
taint labels is done in an asynchronous manner . By implementing such a 
tainting logic mainly in the intermediate representation level (more 
concretely, TCG IR level), it becomes easy to extend tainting support to
 a new CPU architecture.  								 </p><h2><a name="Event-driven_programming_interfaces"></a>Event-driven programming interfaces<a href="#Event-driven_programming_interfaces" class="section_anchor"></a></h2><p>DECAF
 provides an event-driven programming interface. It means that the 
paradigm of ”instrument” in the translation phase and then analyze in 
the execution phase” is invisible to the analysis plugins. The analysis 
plugins only need to register for interested events and implement 
corresponding event handling functions. The details of code 
instrumentation are taken care of by the framework.					 </p><h2><a name="Dynamic_instrumentation_management"></a>Dynamic instrumentation management<a href="#Dynamic_instrumentation_management" class="section_anchor"></a></h2><p>
						 To reduce runtime overhead, the instrumentation code is inserted 
into the translated code only when necessary. For example, when a plugin
 registers a function hook at a function’s entry point, the 
instrumentation code for this hook is only placed at the function entry 
point. When the plugin unregisters this function hook, the 
instrumentation code will also be removed from the translated code 
accordingly. To ease the development of plugins, the management of 
dynamic code instrumentation is completely taken care of in the 
framework, and thus invisible to the plugins.   </p><h1><a name="2."></a>2. <a href="http://code.google.com/p/decaf-platform/wiki/build_conf" rel="nofollow">Startup</a><a href="#2." class="section_anchor"></a></h1><h1><a name="3."></a>3. <a href="https://code.google.com/p/decaf-platform/wiki/decaf_plugins" rel="nofollow">Tutorials</a><a href="#3." class="section_anchor"></a></h1><h1><a name="4."></a>4. <a href="https://code.google.com/p/decaf-platform/wiki/plugin_sample" rel="nofollow">Plugin Demo</a><a href="#4." class="section_anchor"></a></h1><h1><a name="5."></a>5. <a href="https://code.google.com/p/decaf-platform/wiki/decaf_interfaces" rel="nofollow">DECAF interfaces</a><a href="#5." class="section_anchor"></a></h1><h1><a name="6._Trouble_shooting"></a>6. Trouble shooting<a href="#6._Trouble_shooting" class="section_anchor"></a></h1><h1><a name="7."></a>7. <a href="http://code.google.com/p/decaf-platform/wiki/DecafAutomation" rel="nofollow">DECAF Automation</a><a href="#7." class="section_anchor"></a></h1><p>If you have any other questions,please post them on <a href="http://groups.google.com/group/decaf-platform-discuss" rel="nofollow">Forum</a> </p>
 </div>
 </div>
 </td></tr><tr>
</tr></tbody></table>
 </div>



<script type="text/javascript" src="DECAF_files/dit_scripts.js"></script>



 


</body></html>