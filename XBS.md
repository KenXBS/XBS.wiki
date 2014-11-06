## Why XBS?
XBS is a generic software development & execution platform. XBS is a mixed of component-based and process-flow based. Besides the benefits derived from [http://en.wikibooks.org/wiki/Computer_Programming/Component_based_software_development#Impacts_of_CBSD component-base programming] paradigm, using XBS, you can:
 * Visually model application process, by graphically defining component interface, process (and event) flow, process interaction, and process lifetime. 
 * Write once and adapt to various hard-ware environment. Due to its loose-coupled nature, XBS application can be deployed on from single machine to a large clustered computer farm, with same code base. XBS application server provides off-the-shelf functions for enterprise level applications: failover, load balance, distributed transaction, real-time tracing and monitoring, etc.     
See [#Screen_Shots]

==What is XBS?==
XBS is a generic application development platform to design and execute dynamic, composite (loose-coupled) applications, from simple desktop application, web application, to large distributed enterprise system. XBS is a complete application development environment. It provides visual IDE, Application Server, application execution management console, and application unit-test framework. [#Architecture_Diagram]

XBS is a mixed of component-based and process flow based application development platform. A XBS application, at runtime, is made up of a set of (sequentially flowed or parallel executed) collaborated process. A process is an instance of a XBS component. XBS component is a software block that has well-defined interface and encapsulate semantically related functions. XBS component can be directly coded with programming languages (C/C++, Java, .Net languages …), or be further modeled by code nodes, sub components or, node calling other shared XBS components. 

XBS IDE is a graphical application process modeling tools. XBS uses graph notations to define component interface, runtime process scope, lifetime, flow and all other kinds of interactions among processes. Each component have inputs, multiple outcomes (each outcome has its own set of outputs). Component interface can also have inlet/outlet calls, inlet/outlet events, to support all kinds of communications between processes. That make it easy to split application logic into smaller components. Make it easy for application logic review and modification. See [#Screen_Shots]

XBS application is loose-coupled. It’s loosed, at runtime. That makes possible to distribute processes to multiple servers. On the other hand, it’s tightly coupled, at design time. Even a large enterprise application can be developed as one XBS project. Multi-application system is modeled based on one set of components; UI and server-side logics are developed together within one project, even one component. That is different from loose-coupled SOA based applications, which is developed as multiple applications and become hard to manage when application grows. For XBS, a web service is just a regular component, executed remotely.

XBS components can be individually deployed, configured, executed among XBS application servers. XBS application can fit various hardware environments. It can be deployed on from single machine to a large computer farm, without any code change. XBS application servers also provides off-the-shelf features for distributed application, like fail over, load balancing, distributed transaction, etc. For example, using XBS application execution console (or programmatically), a component can be configured to run on a predefined server set (‘Role’ in XBS). When need more computation power, just add machines to the server set. XBS cluster will automatically balance load to added machines.

==Platform Components==

  * _<font color="blue">IDE</font>. XBS IDE provides graphical application processes modeling tools, to define components, nodes, events, resources, etc. and link them together to form application processes. Meanwhile, the IDE also provides programming environment to code for 'UI' and 'Code' nodes, with various programming languages, e.g. Java, C/C++, C#, Java Script etc. In addition, XBS IDE provides a <font color="blue">test harness infrastructure</font> to facility QA processes. It can help with both unit test of each component, and integration test, to make sure it covers all the code paths. _

  * _<font color="blue">Application server</font>. XBS provides rich-featured distributed application execution environment. It provides out-of-shelf features for enterprise class applications, like <font color="blue">failover, load balancing, events processing, distributed transaction, etc. </font>XBS supports diverse types of accesses: Web/Mobile portal, Web Services and back-ground jobs (scheduled or triggered by events, e.g. to periodically clean up log, database, events trapping, etc.). Multiple applications can simultaneously run on one set of XBS runtime environment. _

  * _<font color="blue">Cluster Management Console</font>. XBS provides a web-based, centralized management console for application execution.  Administrators can be remotely and centralized to configure, monitor and troubleshooting application's execution among all the clustered application servers. Remote management makes XBS platform <font color="blue">Cloud</font> ready: XBS application can be run (wholly or partially) in Cloud, and managed remotely by its owner. _

  * _<font color="blue">Test harness platform</font> to facility unit and integration test._
  
==Relationships with latest IT technologies==

   * <font color="blue">Event-driven</font> XBS modeling is event-enabled. XBS execution environment handles local and remote, system and application events.

  * <font color="blue">Test-driven</font> XBS provides unit & integration test framework to facility test-driven development or QA process.
  
  * <font color="blue">SOA</font> XBS is Web Service enabled. A XBS module/node can be simply a proxy to call third party web service. On the other hand, a XBS module/node can be configured to provide SOAP interface to be invoked as a web service by other application. In addition, XBS execution environment provides SOA infrastructure for applications.

  * [https://en.wikipedia.org/wiki/Grid_computing Grid Computing] XBS platform can connect to a Grid environment, to support massive distributed computing applications.

  * <font color="blue">Business Process Management (BPM)</font> XBS is an excellent BPM application development platform: XBS modeling can be used as a foundation for domain-specific modeling; XBS execution environment provides many off-the-shelf features for BPM applications, e.g. monitor, analyze, events trap, etc.
 

==Architecture advantages==

As shown in Figure [#Architecture_Diagram], XBS application is made up by a set of loosely coupled components. Each components can be individually deployed on servers in a heterogeneous <font color="blue">computer farm</font> environment. Blessed by that architecture, XBS brings significant advantages for application development and execution:

  * <font color="blue">Highly scale-able</font>.  At design time, XBS application scales smoothly and easily from an initial project to a full enterprise-wide program. At runtime,  XBS application throughout can be easily scaled up by adding more application servers and deploying more instances of bottle-necking modules. XBS does load-balancing between them. 

  * <font color="blue">Highly available</font>. Because XBS does fail-over and load balancing among instances of modules, application servers can be shut down with zero application down time.

  * <font color="blue">Highly reliable</font>. XBS application is transaction protected.
  
  * <font color="blue">Highly customize-able and extendable and support template programming</font>. Application can purposely design some modules to be customized by application consumers. They can also re-implement some module to extend the application's functionality. One module can be big as a sub-system. XBS developers can make *templates* for vertical applications, such as a telecom or healthcare framework that includes pre-defined processes, rules, dashboards and user screens that need only to be customized for use.

  * <font color="blue">Highly flexible</font> with IT environment. XBS application is develop once and fit all. XBS application can be deployed onto from single machine to a large size of server farm environment, without code change. Application can be configured at module level on a specific machine or network. For example, resources extensively accessing modules can be deployed close to the resource (i.g. same sub-net or on the same machine), or computation extensive modules to a CPU-powerful machine,  to obtain most optimized performance.

  * <font color="blue">Highly dynamic and lower cost of ownership</font>. Except Code nodes, most of application logic is modeled by graphical tools and transformed to execution by XBS. That accelerates the lifecycle of application development. XBS application is agility and dynamic. XBS modules is well-encapsulated and reusable. Application processes can be easily revised (by simply re-linking modules or nodes), to response ever-changing requirement. XBS application can employ XBS event facilitates to be self-tuned also. 

  * <font color="blue">XBS IDE is visualized and easy to use.</font> For program coding, there is not XBS proprietary programming language or script to learn. XBS 'Code' nodes can be coded using different existing programming languages, to meet development team's skill sets, or by mandatory requirement to interface with legacy system (e.g. only C/C++ API available). Calls between nodes are handled by XBS run time. They can be easily changed between synchronized and asychronzed. So, for example, to XBS developer, Java node calls C/C++ node in the same way of calling a Java node, there is no need JNI programming effort. UI codes can use any web UI frameworks, jQuery, Extjs, Mootools, etc. UI designer has flexible to build multiple set of nodes for differnt kind of devices, e.g. web browser or Mobile device. And they are sharing the same set of code nodes. In addition, UI designers can work on UI nodes and meanwhile, programmers work on code nodes. XBS has zero learning curve for experienced developers. There is no 'XBS script or XBS language" such thing.

  * <font color="blue">Effective project management.</font> Since application is split into modules and nodes, project manager can balance the work load to team members at more granularity. It's also easier and more accurate for project manager to measure risk and effort; estimate project size, complexity and progress; set mile stone and collaborates with QA team.  

  * <font color="blue">XBS IDE is visualized and intuitive.</font> It makes possible for other project stakeholders (business analyzer or architects) to use the IDE, to design, review and analyze the application processes. On the other hand, coders use the IDE to implement application module's nodes, using their favorite programming languages. IDE provides native programming language environment for coding. XBS provides code assistance and syntax check. Any interface changes will be captured in code. That make sure node's implementation and interface are always synced.
   
  * <font color="blue">XBS application server provides rich off-the-shelf features </font>to facilitate application run-time. Those are most demanding features for large enterprise class applications,like fail-over, load balance, distributed transaction, cross-server communication,task scheduler, event trap etc. That would significantly reduce application development effort, and time to market.
 
  * <font color="blue">XBS also provides a centralized web-based admin console</font> for application execution. It is used to deploy, configure, schedule, on/off, monitor and trouble shooting, analyze application execution. [#XBS_admin_console]

  * <font color="blue">XBS applications are cloud ready,</font> due to XBS provided centralized management capability. XBS run time is good candidate for application cloud hosting. XBS application can be run (wholly or partially) on Cloud, and be managed by application owner from remote.


==Architecture Diagram==
http://xbs-application-development-platform.googlecode.com/files/xbs%20architecture%20diagram.jpg

==Screen Shots==
===1. A typical application module===
_The following screen shot exhibits a typical application logic flow: init some required system components (e.g. authentication process), show user a log on page, it calls 'authentication' module/process to validate user according to user typed credentials. If 'success', it get user type from authentication module and then return to XBS engine. XBS engine, as design, opens corresponding window according to user type. If 'failed', it return 'Exception' outcome with error message to XBS (or you can easily add a UI node to show the message to user.)_

https://xbs-application-development-platform.googlecode.com/svn/wiki/images/Main.png

===2. The 'Auth' module===
_The following screen shot shows the 'authentication' module of the above application. It's started by 'init' node of the above main module. It, in turn, starts authentication db and ready for two external calls: DoAuth and GetUserInfo. The module is long time process and designed to provide services to other process. It also generate an OUT event when auth db got problem. The event is delivered to other processes as designed._

<img src="https://xbs-application-development-platform.googlecode.com/svn/wiki/images/auth.png" />

===3. Connection Configure===
_The following screen shot depicts the connection configure window. Node's inputs can be configured to be some from last node's outputs, some from module data, or hard-coded value.

<img src="https://xbs-application-development-platform.googlecode.com/files/property%20window.PNG" width="500" />


===3. App main module in Expanded view===
_The following screen shot shows the same application module as the above one, with its login module expanded in-line. That should be convenient for application processes review. _

http://xbs-application-development-platform.googlecode.com/files/app%20main%20large.PNG

===XBS admin console===
_The follow is a screen shot of XBS Admin Console (It self is an web application developed with XBS framework). On the left panel, it shows the lists of application modules and all the application servers. Each module has a deployment number. If more than 2, means the module is deployed on multiple workers and therefore, it has fail-over and load balancing. If it's "1", the module may become single failure point. The right side of window exhibits the monitor/profile tab. It provides valuable application execution statistics data: the usage of module instance pool, number of calls and average execution time for each module and its nodes, etc._

http://xbs-application-development-platform.googlecode.com/files/xbsadmin_monitor_highlighted.PNG

===Demo: a three-page wizard module===
https://xbs-adf.googlecode.com/files/wizard%20demo%20module.PNG

===Screen shot: The 'Main' module of XBS Cluster Management Console===
_XBS Cluster Management Console itself is a XBS application. The following is the screen shot of its 'main' module._

https://xbs-application-development-platform.googlecode.com/svn/wiki/images/XBS%20Server%20module.png

----
==Project status==
_The project is under development ...

_We have released a beta version and welcome interested people to give it a try.

_We also welcome interested developers to join our development team!

_We are looking for investment or partners. 