#  **_Welcome to My first Github Account_**
 

# Table of Contents

1. [Articulate the concept of quality in software](#chapter1)
2. [Manage the software defect process](#chapter2)
3. [Devise and implement unit tests](#chapter2)
4. [Develop appropriate functional tests](#chapter2)
5. [Utilize tools to automate the source code management process](#chapter2)
6. [Develop software scalability testing model](#chapter2)
7. [Implement project management methods](#chapter2)


## Chapter 1: Articulate the concept of quality in software<a id="chapter-1"></a>



<img src="http://www.educatinguk.com/wp-content/uploads/2016/10/quality-assurance.jpg" align="right">







It is critical for software to run smoothly and without error for success of a business and safety. All software should be created under the ISO standard. The ISO-19011 (Management System series of International Standards), outlines the importance of audits to manage an organizations quality process. A international standard for the evaluation of software quality, ISO/IEC 25010:2011, defines quality with an 8 point model:

* Functionality
* Performance
* Compatibility
* Reliability
* Maintainability
* Security
* Portability

Usually the quality of software is measured by the amount of bugs or defects present in the software, or by measuring bugs and defects per thousand lines of code.[1] There are five different perspectives on software quality, conceived by Kitchenham, Plfeeger and Garvin:[2]

* Transecndental Perspective: This is what the aim of the program should be.
* User Perspective: This should meet the users needs.
* Manufacturing Perspective: Must follow Iso standards such as ISO 9001.
* Product Perspective: Measured by certain characteristics of the program.
* Final Perspective: Different perspectives may have different importance.

According to Deming, "The difficulty of defining software quality ist to translate future needs of the user onto measurable characteristics".[3] The Consortium for IT Software Development (CISQ) have a 4 point quality model of "What's" to be achieved:

* Reliability.
* Efficiency.
* Security.
* Maintainability.

In some ways, the standard of software quality is clear as an idea, but when it comes to implementation it can become unclear. It can be difficult to describe what quality means. This meaning may also vary form person to person, and company to company. David Garvin sums this up neatly and accurately saying that, "Quality is an unusually slipper concept, easy to vizualise and yet exasperatingly difficult to define." (David Garvin 1988).

References:

[1] A. Sukoco, Fac. of Comput. Sci., Univ. Bandar Lampung, Indonesia, 978-1-4673-1459-6, 14-15 Aug 2012

[2] D. A. Garvin, Managing Quality - the strategic and competitive edge. New York, NY: Free Press [u.a.], 1988

[3] W. E. Deming, "Out of the crisis: quality, productivity and competitive position". Cambridge University Press, 1988.





## Chapter 2: Manage the software defect process<a id="chapter-2"></a>

There are following parts to manage the process:

Defect Prevention, Baseline delivery, Defect Discovery, Defect Resolution and Process Improvement.

Defect management process can be understood by diagrammatically:

<div>
<img src="https://intensetesting.files.wordpress.com/2014/06/defect-management-process.png" align="right" width="125%">
</div>


**Defect Prevention**: It is a process of improving quality and productivity by preventing the injection of defects into a software product. It is virtually impossible to eliminate the defects altogether.








## Chapter 3: Devise and implement unit tests<a id="chapter-3"></a>

<div>
<img src="https://i1.wp.com/www.tugberkugurlu.com/Content/images/Uploadedbyauthors/wlw/1934ffeb460c_FB47/you-need-some-tests-yo.jpg" align="left">
</div>

“In computer programming, unit testing is a software testing method by which individual units of source code, sets of one or more computer program modules together with associated control data, usage procedures, and operating procedures are tested to determine if they are fit for use”.[1] The main objective of unit testing is to isolate parts of a program , and test each section individually to determine which lines of code is correct and which lines of code have errors.



### Advantages of Unit Testing

Software unit testing can aid in finding problems prematurely. By writing the unit test code before the main code itself can be a huge advantage and time saver. It is essential to test code before it is shipped off to testers and clients. It would be of better interest to test each section of code as it is made to ensure code is perfect each section, rather than running into hundreds of errors at the final run of the program. Another huge benefit of unit testing is that the programmer can change code later on and the room to facilitate change has improved drastically. The process of regression testing is to create test cases for all methods and snippets of code so that whenever the programmer changes a snippet of code and the program records a fault , it can be spotted quickly.


### Disadvantage of Unit Testing

Unit testing, although has many advantages, also has many disadvantages. According to Cramblitt, Bob (2007) “unit testing by definition only tests the functionality of the units themselves. Therefore, it will not catch integration errors or broader system-level errors (such as functions performed across multiple units, or non-functional test areas such as performance)”[2]

### Extreme Programming

Unit testing is the main building block to extreme programming. “Extreme programming relies on an automated unit testing framework” Agile Sherpa (2010) .The main reason for the implementation of unit testing in extreme programming is to stop the programmer from haulting and refactoring.Unit testing is extensively exhausted in terms of extreme programming because of its constant and repetitive testing. Agile Sherpa. (2010)[3]

REFERENCES

[1] Kolawa, Adam; Huizinga, Dorota (2007). Automated Defect Prevention: Best Practices in Software Management. Wiley-IEEE Computer Society Press. p. 426. ISBN 0-470-04212-5.

[2]Cramblitt, Bob (2007-09-20). "Alberto Savoia sings the praises of software testing". Retrieved 2007-11-29.

[3]"Agile Emergent Design". Agile Sherpa. 2010-08-03. Retrieved 2012-05-08.




## Chapter 4: Develop appropriate functional tests<a id="chapter-4"></a>


<img src="https://crowdsourcedtesting.com/resources/wp-content/uploads/2016/02/functional-testing.png" align="left">

### What is Functional Testing?

Functional testing examines how your hardware, software, Web site, or internal application executes its requisite functions, and is vital for assuring the quality of released software. It includes testing of user commands, data manipulation, searches, business processes, user screens, and integrations. Validating an application or Web site in this manner ensures conformity to its specifications and the correct performance of all of its functions. 

This is executed as a series of tests which validates the products behavior, feature by feature, using a wide range of normal as well as erroneous input data. This can involve testing of the product’s user interface, APIs, database, security, installation, network, etc.

Performing functional testing at the user interface level is crucial as it can reveal many deficiencies not immediately apparent when conducting a source code review. First priority is given to testing the application’s usability rather than the complexity of the application’s internal workings. Regardless of the quality of the underlying code, if the user interface doesn’t work, the result is an inefficient and frustrating experience for the user.

### Good functional testing practices and traits

* Be flexible, so the team´s members can switch tasks dynamically to adapt to changing requirements.
* Create a ranking to prioritize the test cases. 
* Maintain traceability between the requirements, test cases and bugs.
* Cover the main business flows.

REFERENCES:

Functional Testing Best Practices - Belatrix Software
Belatrix Software. (2017). Functional Testing Best Practices - Belatrix Software. [online] Available at: http://www.belatrixsf.com/whitepapers/functional-testing-best-practices/ [Accessed 22 Sep. 2017].

## Chapter 5: Utilize tools to automate the source code management process<a id="chapter-5"></a>
 
<img src="https://www.escrowalliance.nl/en/wp-content/uploads/2012/01/Source-Code-Management-by-Escrow-Alliance-Management-of-Source-Code-300x192.png" width="150%" align="right">

# Managing Source Code

Managing source code does not typically address the issues of project and and team mangement, although they can be tightly related. Source Code Management as described on this page primarily involves tracking the modifications to code. Tracking modifications assists development and colloaboration by providing a running history of development and helping to resolve conflicts when merging contributions from multiple sources. Software tools for source code management are sometimes referred to as "Source Code Management Systems" (SCMS), "Version Control Systems" (VCS), "Revision Control Systems" (RCS) or simply "code repositories" depending on what features they provide or how they are being used. A "repository" typically refers to one source code development project within a system.

Approved source code management systems should include the following features:

* Authenticated access for commits
* Revision history on files
* Atomic commits of multiple files
* Versioning/Tagging

**Software developed by Information Technology Services will be maintained in a source code management system.**

Code generated by automated processes (like compilation) and libraries which are external to a project are not required to be in a repository.

Information Technology Services provides the following source code management systems:

<a href="https://about.gitlab.com"> GitLab </a>

REFERENCES:

Network, U. (2017). Source Code Management | IT Best Practices | University of Nebraska–Lincoln. [online] Its.unl.edu. Available at: http://its.unl.edu/bestpractices/source-code-management [Accessed 22 Sep. 2017].









## Chapter 6: Develop software scalability testing model<a id="chapter-6"></a>



# Scalability Testing: Checking Whether a Site Performance Can Scale Up

<img src="https://support.smartbear.com/loadcomplete/docs/_images/use-cases/scalability-test-server-config1.gif" width="51%" align="right">

Scalability testing lets you determine how your application scales with increasing workload.

Suppose, your company expects the six-fold load increase on your server within the next two months. You may need to increase the server performance and shorten the request processing time to better serve visitors. If your application is scalable, you can shorten this time by upgrading the server hardware, for example, you can increase the CPU frequency and add more RAM. Also, you can improve the request performance by changing the server software, for example, by replacing text-file data storages with SQL Server databases. To find a better solution, first, you can test hardware changes, then software changes and after that compare the results of the tests.

Scalability testing can give answers to the following typical questions:

* How do hardware and software changes affect the server performance?

* Is it possible to increase the application’s productivity by upgrading the server hardware?

# Creating a Scalability Test

Normally, scalability testing is performed as a series of load tests with different hardware (or software) settings while keeping other testing environment conditions unchanged. When you perform scalability testing, you can vary the CPU speed, the number and type of servers, the amount of available RAM, and so on.

1. Record one or more user scenarios.

2. (Optional) Modify the recorded scenarios. For example, you can provide scenarios with variable data by replacing hard-coded parameters of requests with variables. See Editing Recorded Requests.

3. Verify the scenario to make sure that the recorded requests are played back correctly. See Verifying Scenarios and Tests.

4. Create a test with the desired number of virtual users and configure virtual user settings - the scenarios that various users will run, the user bandwidth, browser and so on. For more information, see Creating and Configuring Load Tests.

5. (Optional.) You can also specify additional settings that allow you to estimate the performance of the tested web application. For example, using these settings you can specify the maximum amount of time that LoadComplete can spend on downloading the tested web pages. Therefore, each time the page load time or the time to first byte exceeds the specified value, LoadComplete posts an error to the test log. For more information on these settings, see Quality of Service Settings.

6. Run the test. LoadComplete will simulate user requests.

7. Make changes to the server software or hardware. For instance, you can improve database access algorithms, employ data caching or upgrade the CPU and RAM of the server computer.

8. Repeat the series of tests specifying the same number of virtual users as in the previous test.


REFERENCES:

Support.smartbear.com. (2017). Scalability Testing: Checking Whether a Site Performance Can Scale Up | LoadComplete Documentation. [online] Available at: https://support.smartbear.com/loadcomplete/docs/use-cases/scalability-testing.html [Accessed 22 Sep. 2017].


## Chapter 7: Implement project management methods<a id="chapter-7"></a>


img src="https://i1.wp.com/explore.easyprojects.net/wp-content/uploads/2012/08/project-management.png?resize=952%2C640&ssl=1">

If you want to make your projects flow faster and with less wasted effort, there are a variety of project management methodologies you can use. Though each of them has their own advantages, they may not apply to the projects your team is working on. It’s probably wise to thoroughly review each methodology too see if it fits well with your project. Keep in mind that you can always adapt your team’s workflow process if it doesn’t perfectly match up. That way, you can maximize the project management methodology’s effectiveness.

# 1. Waterfall Project Management
Traditional, or “waterfall” project management handles things sequentially, from the concept and planning phase through to development and quality assurance and finally project completion and maintenance. Project requirements are usually defined at the beginning, with little to no alterations to the plan unless absolutely necessary. The waterfall methodology is used most often for large-scale software development projects where thorough planning and a predictable process are paramount.

# 2. Agile Project Management
Agile project management focuses on adaptability to changing situations and constant, regular feedback – whether it’s from the client or from other members of the team. This is ideal when clients or management need to be in on the production process, resulting in changing requirements and drastic shifts in team assignments. Agile project management is usually ideal for smaller software projects and/or those with accelerated development schedules.

# 3. Critical chain / path
As opposed to waterfall and agile project management, that focus more on schedules and tasks, the critical chain project management methodology is geared more towards solving resource problems. Each project has a certain set of core elements, called a critical chain (sometimes referred as critical path), that establish a project’s minimum timeline. The critical chain methodology devotes adequate resources to this critical chain while devoting enough resources to other tasks such that they can run concurrently, but still have enough of a buffer to reassign resources when needed. This setup is ideal for resource-heavy teams, or for those who have enough flexibility in their team members’ respective skill sets.

# 4. PRiSM
Projects integrating Sustainable Methods (PRiSM) was developed by GPM Global as a means of creating a methodology that took environmental factors into account while being a repeatable, efficient process that could easily be incorporated into various large-scale projects. PRiSM is unique in that it is one of the few project management methodologies that requires and rewards project managers with accreditation. PRiSM is used primarily for large-scale real estate development or construction/infrastructure projects that may result in adverse environmental effects.

# 5. PRINCE2
PRINCE2 is a government-endorsed project management methodology, released and supported by the UK government in 1996. It is a very process-oriented methodology, dividing projects into multiple stages, each with their own plans and processes to follow. Like PRiSM, PRINCE2 requires accreditation via exams. PRINCE2 is a complicated yet thorough methodology, but the project manager needs to determine whether or not it will scale properly with their specific requirements.


REFERENCES:

Project Management Blog: Tips & Tricks | Easy Projects. (2012). 5 Effective Project Management Methodologies and When to Use Them. [online] Available at: https://explore.easyprojects.net/blog/project-management-methodologies [Accessed 22 Sep. 2017].