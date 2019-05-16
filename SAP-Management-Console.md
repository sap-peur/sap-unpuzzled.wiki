Comes as an applet.

# Environment
- MacOS Mojave (10.14.2)
- Oracle JDK java version "1.8.0_211", Java(TM) SE Runtime Environment (build 1.8.0_211-b12), Java HotSpot(TM) 64-Bit Server VM (build 25.211-b12, mixed mode)
- IntelliJ IDEA 2019.1.1 (Community Edition)
Build #IC-191.6707.61, built on April 16, 2019
JRE: 1.8.0_202-release-1483-b44 x86_64
JVM: OpenJDK 64-Bit Server VM by JetBrains s.r.o
macOS 10.14.2

# Preconditions
Have a SAP server at hand ;-)

The following placeholders are used in this document:
- `[HOST]` will refer to your SAP Node. This hostname must resolve to the node's IP.
- `[INSTANCE]` will refer to your SAP Instance number running on host. Two digits. Usually 00 or 01.

Examples use `[HOST] = SAP01D` and `[INSTANCE] = 01`.

# Documentation
SAP Management Server is a HTTP interface providing a Java Applet.

Base URL ist `http://[HOST]:5[INSTANCE]13/` [Link](http://SAP01D:50113).
Yo will be redirected to an applet url like this:
http://SAP01D:50113/sapmc/sapmc.html?SID=NPL&NR=01&HOST=SAP01D

# Running the Applet
1. Create a new IntelliJ Project
1. Add a run configuration
1.1. Point the url to your SAP instance: http://[HOST]:5[II]13  [Link](http://SAP01D:50113). <br/><img src="res/img/run-applet-intellij.png" height="100" align="top" />
1. Run the new configuration<br/><img src="res/img/sap-management-console.png" height="100" align="top" />
1. Login using `npladm` and it's linux account password  ...
