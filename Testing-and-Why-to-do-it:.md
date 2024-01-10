# What is performance testing?

Performance testing is the process of assessing how well a system performs in terms of responsiveness and stability under specific workloads. These tests aim to evaluate speed, robustness, reliability, and the appropriate sizing of an application. Key performance indicators include:

*     Browser, page, and network response times
      Server request processing times
*     Server request processing times
*     Acceptable concurrent user volumes
*     Processor memory consumption
*     Number and types of errors that may occur with the application

_Performance testing_ encompasses various assessments to verify an application's speed, robustness, reliability, and proper sizing. It analyzes indicators such as browser, page, and network response times, server query processing time, acceptable concurrent user volumes, CPU memory consumption, and the types of errors that may arise during application use.

# Why Test the Performance of Your System?

In essence, performance testing is crucial to ensure that your system not only meets the expected service levels in production but also delivers a positive user experience. Application performance stands as a pivotal factor influencing adoption, success, and overall productivity.

Addressing performance issues in a live production environment can be prohibitively expensive. Hence, the optimization of a continuous performance testing strategy becomes pivotal for the success of an effective digital strategy.

Before embarking on the performance testing process, it's essential to consider the following for shaping a forward-thinking plan:

*     Why is system performance testing important?
*     When is the right time to conduct performance testing?
*     What are the different types of performance tests?
*     What does performance testing measure?
*     What is the process for performance testing?
*     What are the characteristics of effective performance testing?
*     What are the performance testing success metrics?
*     Why automate performance testing?
*     Should we automate performance testing
*     How to automate performance testing?
*     Why might it be useful to use specific performance testing tools, especially for those in DevOps?

# System Performance Testing - Is It Important?

Conducting performance tests is crucial for ensuring that your software meets the expected service levels and delivers a positive user experience. These tests unveil areas for improvement in **_speed, stability, and scalability_** before your app hits production. Releasing applications to the public without proper testing can result in various issues, tarnishing your brand reputation, sometimes irreversibly.

The adoption, success, and productivity of applications hinge directly on the effective implementation of performance testing.

Resolving production performance problems can cause incredibly large headaches ranging from time, money, to user frustration. A continuous optimization performance testing strategy becomes paramount for the success of a solid digital development.

# When is the Right Time to do Performance Testing?

In short, you should be testing through the _entire_ app lifecycle

Whether it's for web or mobile applications, the application lifecycle comprises two critical phases: _development_ and _deployment_. Operational teams expose the application to end-users within the product architecture during testing in each phase.

During the development phase, performance tests focus on components such as web services, microservices, and APIs. Testing these components early allows for early bug detection, typically resulting in lower rectification costs.

As the application evolves, it's crucial for performance tests to become increasingly comprehensive. However, caution should be exercised to avoid inflating your testing suite with redundant tests. Over-testing can be time-consuming, and it's essential to streamline the process. Adopting a testing philosophy like BDD (Behavior-Driven Development) can significantly reduce the time required for your testing suite.

In certain scenarios, conducting tests during deployment becomes essential, particularly when replicating a production environment in the development lab is either challenging or cost-prohibitive.

# Different Types of Performance Tests

Performance testing comes in various forms, each serving a specific purpose. The key types include:
Load Tests

### Load testing 
Simulates the behavior of virtual users to replicate real-world application usage. By mimicking realistic conditions and load scenarios, this test helps identify potential bottlenecks and assesses the need for adjustments to the application's architecture.
Unit Tests

### Unit testing
Focuses on simulating transactional activities from a functional test campaign, aiming to isolate transactions that may disrupt the system. (ie Testing certain front-end only items)

### Stress testing
Evaluates how systems perform under peak activity conditions. These tests progressively increase the number of users during the testing period to assess system behavior under intense loads.

### Soak testing
Involves increasing the number of concurrent users and monitoring system behavior over an extended period. The objective is to observe if sustained, intense activity over time leads to a potential drop in performance levels, placing excessive demands on system resources.

### Spike Tests
Explores the implications on system operation when activity levels surge above average. Unlike stress testing, spike testing considers both the number of users and the complexity of actions performed, incorporating an increase in various business processes.

### Smoke Tests
Also known as confidence or sanity (regression) testing, is a preliminary test in computer programming and software testing aimed at revealing simple failures that could lead to rejecting a potential software release. It involves a subset of test cases focusing on essential functionality to assess if the main functions of the software are working correctly. In the DevOps paradigm, the inclusion of a build verification test step signifies a hallmark of the continuous integration maturity stage. TL;DR Smoke tests are testing the BARE minimum of making sure your app is working properly, nothing built prior to new code is broken, and tabling testing the 'bells and whistles'.  According to Microsoft, smoke testing is 'the most cost effective method for for identifying and fixing defects in software"[(Microsoft Testing)](https://learn.microsoft.com/en-us/previous-versions/ms182613(v=vs.80)?redirectedfrom=MSDN)

# What Does Performance Testing Measure?

Performance testing evaluates crucial success factors like response times and potential errors. By analyzing performance results, you can confidently pinpoint bottlenecks, bugs, and mistakes, enabling informed decisions for optimizing your application. Common issues highlighted by performance tests include speed, response times, load times, and scalability.

### Excessive Load Times:
The allotment required to start an application, known as excessive load time, should be minimized—ideally a few seconds—to provide the best user experience.

### Poor Response Times:
The interval between a user inputting information and the application's response is termed poor response time. Lengthy response times significantly diminish user interest in the application.

### Limited Scalability:
Limited scalability indicates an issue with the application's adaptability to varying user numbers. While performing well with a few users, it may deteriorate as user numbers increase.

### Bottlenecks:
Bottlenecks are system obstructions that decrease overall application performance. Typically caused by hardware issues or sub-optimal code, identifying and addressing bottlenecks is crucial for optimal system functionality.

# What is the Process for Performance Testing?

While testing methodologies may vary, there is a generic framework to address the specific purpose of performance tests: ensuring proper functionality in diverse circumstances and identifying weaknesses.

    ## 1.  Identify the Testing Environment:
    Before initiating the testing process, it's crucial to understand the details of the hardware, software, and network configurations in use. This comprehensive knowledge facilitates the identification of potential issues during testing. You can never ever _ever_ say 'Well it works on my machine'.

    ## 2.  Identify Performance Acceptance Criteria:
    Clearly define the success criteria for the application before conducting tests, recognizing that these criteria may vary across projects. When determining success criteria proves challenging, using a similar application as a benchmark is recommended.

    ## 3.  Define Planning and Performance Testing Scenarios:
    To execute reliable tests, determine how various types of users might interact with your application. Identifying key scenarios and data points is essential for conducting tests that mimic real-world conditions. The process includes:
        *  Setting up the testing environment
        *  Implementing test design
        *  Running and monitoring tests
        *  Analyzing, adjusting, and re-executing tests

After conducting tests, analyze and consolidate the results. Implement necessary changes to address identified issues, and _repeat_ tests to ensure the elimination of any remaining issues.

# What are the Characteristics of Effective Performance Testing?

Effective performance testing involves realistic tests with sufficient depth, going beyond merely simulating large transaction (stress) volumes. It's about anticipating _real user scenarios_ to gain insights into how your product will perform in a live environment.

The best performance tests generate vast amounts of data but prioritize quick and accurate analysis to identify all performance problems and their root causes. In the context of Agile development methodologies and DevOps practices, performance tests must remain reliable and align with the accelerated pace of development, testing, and production cycles.

To keep testing costs manageable, many companies opt for automating their testing processes.

# Performance Testing Success Metrics

Before initiating testing, it is essential to clearly define critical metrics to gauge the success of your performance tests. In a BDD testing philosophy, these metrics should be conversed over and agreed on by the Three Amigos -- The Product Owner, The Tester, and The Developer. Some examples of parameters:

  *     Response times
  *     Time spent by the processor on non-idle threads
  *     Utilization of a computer's physical memory for processing
  *     Network interface bandwidth in bits per second
  *     Disk activity time with read/write requests
  *     Bytes used by a process that cannot be shared with others (measuring memory leaks)
  *     Virtual memory usage
  *     Pages written or read to disk to resolve hardware page defects
  *     Overall processing rate of faulty pages by the processor
  *     Average number of hardware interruptions received/processed by the processor per second
  *     Average read/write requests queued for the selected disk during a sampling interval
  *     Length of the output packet queue
  *     Total number of bytes sent/received by the interface per second
  *     Rate at which a computer/network receives requests per second
  *     Number of user requests satisfied by pooled connections
  *     Maximum number of simultaneously active sessions
  *     Number of SQL statements handled by cached data instead of expensive I/O operations
  *     Number of access requests to a file on a Web server every second
  *     Amount of data that can be restored at any time
  *     Locking quality of tables and databases
  *     Maximum wait times
  *     Number of threads currently running/active
  *     Return rate of unused memory in the system (garbage collector)

# Why Automate Performance Testing?

The demands of digital transformation are propelling businesses to expedite the creation of new services, applications, and features, aiming to secure or sustain a competitive edge. Agile development methodologies offer a solution to meet these accelerated timelines.

Despite the widespread adoption of Continuous Integration in Agile and DevOps environments, performance testing often remains a manual process. The objective for each performance tester is to proactively prevent bottlenecks in the Agile development process. To achieve this, integrating automation into the performance testing process **_wherever feasible_** is crucial. This involves running tests automatically within the context of Continuous Integration and automating design and maintenance tasks whenever possible.

While complete automation of performance testing is achievable during component testing, the expertise of performance engineers is still necessary to conduct sophisticated tests on integrated applications. The trajectory of performance testing points towards comprehensive automation across all stages of the application lifecycle in the future.

