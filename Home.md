
# Welcome to the Optimization Services (OS) Home Page



## Introduction

The objective of Optimization Services (*OS*) is to provide a set of standards for representing optimization instances, results, solver options, and communication between clients and solvers in a distributed environment using Web Services. This COIN-OR project provides source code for libraries and executable programs that implement OS standards. See the  [Optimization Services (OS) Home Site](http://www.optimizationservices.org) for more information.   


The *latest release of OS is*:  ![](http://www.coin-or.org/LatestRelease/OS-latest-release.png)

The *latest stable version of OS is*: ![](http://www.coin-or.org/LatestRelease/OS-latest-stable.png)


See  [Optimization Services: A Framework for Distributed Optimization](http://www.coin-or.org/OS/publications/optimizationServices.pdf) for an overview of the Optimization Services project.



== Download and Use the OS Project == 



*PLEASE* read the  OS User's manual at [OS User's Manual](https://projects.coin-or.org/svn/OS/trunk/OS/doc/osUsersManual.pdf) for more information on downloading
and using the OS project.  The  _OS User's Manual_ is particularly important if subversion is used to download the software. 

*Windows Users:* if you are using Microsoft Windows we *strongly recommend*  that you download  [Windows Binaries](http://www.coin-or.org/download/binary/OS/).  This archive contains executables for  the Microsoft Windows operating system and is intended for users of Microsoft Windows who
want to use COIN-OR solvers to solve optimization problems without the need to compile any code. This archive also contains COIN-OR libraries and Visual Studio project files for users 
that want to write applications using Visual Studio.  See [Using CoinLibs](https://projects.coin-or.org/svn/OS/trunk/OS/doc/UsingCoinLibs.pdf) for more detail.

*Binaries* for the most recent release compiled on various platforms are available from the [OS binary download page](http://www.coin-or.org/download/binary/OS). 

*Source code*  is obtained by

 * Downloading  the latest release version from the [OS source code download page](http://www.coin-or.org/download/source/OS), -or-
 * Checking out the source using a subversion client.  Checking out the source code using subversion is explained in the OS User's Manual. If you are already familiar with subversion, the most recent  _release version_ is

svn co https://projects.coin-or.org/svn/OS/releases/2.10.1 COIN-OS

For more information on building COIN-OR projects such as OS see [CoinHelp](http://projects.coin-or.org/BuildTools)

The most recent version of the code is available in the trunk repository and is obtained by

svn co https://projects.coin-or.org/svn/OS/trunk



*XML Schemas:*  the XML Schemas that form the basis of the OS framework are available in zipped files at [OS Schemas](https://www.coin-or.org/OS/os_download.html).  The most recent versions of the schemas are also available in the  svn trunk repository in the *schemas* directory.


## The Optimization Services Project Provides the Following:

1.  A set of XML based standards for representing optimization instances (OSiL), optimization results (OSrL), and optimization solver options (OSoL). There are other standards, but these are the main ones.

2.  A robust API for linear and nonlinear problems.  Corresponding to the OSiL problem instance there is an in-memory object  *OSInstance* along with a set of *get()* and *set()* methods for accessing and creating problem instances.  This is a very general API for linear, integer, and nonlinear programs.  Any modeling language that can produce OSiL can easily communicate with any solver that uses the OSInstance API.  The nonlinear part of the API is based on the COIN project [CppAD](http://projects.coin-or.org/CppAD) by Brad Bell.


3.  A  command line executable *OSSolverService* for reading problem instances (OSiL format, nl format, MPS format) and calling a solver either locally or on a remote server. 


4. Utilities that convert AMPL nl files into the OSiL format and MPS files into the OSiL format. 


5.  Client side software  that is used to create Web Services SOAP packages with OSiL instances and contact a server for solution.

6.  Standards that facilitate the communication between clients and solvers using Web Services. 

7.  Server software that works with Apache Tomcat.  This software uses Web Services technology and acts a middleware between the client that creates the instance and solver on the server that optimizes the instance and returns the result.




## More Documentation

In addition to the _OS User's Manual,_   the OS publication page at the [Optimization Services (OS) Home Site](http://www.optimizationservices.org) contains documents for researchers, developers, and regular users. Documents include papers and presentations, FAQs, API docs and other related references. 

For documentation on using this project see the OS [User's Manual.](https://projects.coin-or.org/svn/OS/trunk/OS/doc/osUsersManual.pdf)



## Supported Platforms

 * GNU/Linux
 * Microsoft Windows
    * CYGWIN/GCC
    * CYGWIN/Microsoft C++
    * MinGW/GCC
    * MSYS/Microsoft C++
    * Microsoft Visual Studio C++
 * Mac OSX (Both Power PC and Intel)
 


## Bug Reports

To submit a bug report click on the *New Ticket* link at the top of the page.  Before submitting  a ticket you must first [register and login](http://www.coin-or.org/usingTrac.html).''


## For more information

 * Go to [Optimization Services (OS) Home Site](http://www.optimizationservices.org) and click about->contact us
 * Go to [OS mailing list](http://list.coin-or.org/mailman/listinfo/OS) hosted at COIN-OR 
 * Email directly to [Kipp Martin](http://www.chicagobooth.edu/faculty/bio.aspx?person_id=12825325568) or [mailto:Horand.Gassmann`@`DAL.CA Horand Gassmann] or [mailto:junma1`@`gmail.com Jun Ma] maintainers of this OS site.




[LatestRelease](./WindowsBinary)




