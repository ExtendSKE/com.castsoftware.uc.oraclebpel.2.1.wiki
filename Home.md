Welcome to the com.castsoftware.uc.oraclebpel.2.1 wiki!

BPEL Extension implemented based on Oracle BPEL2.0 Home Welcome to the BPEL-Extension-Description-Page wiki! Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users 'BPEL Extension' by IT professionals experienced in operating CAST AIP platform for Application analysis.

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.

# **Description** 
The Extension should be used in the following situations: AI Admins who need to analyze applications which use BPEL script and WSDL service file. BPEL script is a language to specify BPEL processes. It provides a compact syntax inspired by scripting languages such as JavaScript and Ruby and a full coverage of all features provided by BPEL.
A BPEL process specifies in which order Web services should be invoked. It means A BPEL process receives a request and to full fill this invokes the involved Web services and then respond back to caller. It’s also possible a Web service can depend on the previous invokes also.

# **Version**
* Version 2.1

# **Use Cases**
* Technology: BPEL

# **Compatibility**
### **This extension is compatible with:**
CAST AIP 8.X

# **Download and installation instructions**
http://doc.castsoftware.com/display/DOC82/Download+your+CAST+AIP+Extensions

**Download the Extension:**
https://extend.castsoftware.com


# **Implementation Patterns:-**

WSDL Process --> BPEL Process --> BPEL Invoke

WSDL Operation -> WSDL Process ->BPEL Process ->BPEL Invoke -> Java Method

# **Objects created which are required only for transactions :**

BPEL Process

BPEL Invoke

Java Method

WSDL Process


# **Quality Rules:-**

Checking Partner link name is unique in same scope

Checking Variable name is unique in same scope

Checking Partner link role exist or not

Checking Event handler contains Atleast-one Alarm event or not

Checking reply tag for conflict

Checking Correlation set name for uniqueness

Checking variable used inside from and to tag should be defined variable

Checking Variable name exist '.' or not (special characters checker)

Checking Variable type exist or not

Checking Operation name should be one in a invoke activity

Checking FaultHandler contains catch or catchALL activity inside it

Checking inside flow tag whether link name is unique or not

Checking if variable attribute is present inside onevent then messsagetype or element attribute must be defined

Checking at least one catch or catch=all inside fault handler

Checking CompensatScope should be used inside faulthandler

