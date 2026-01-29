# CC Lab 2 – Monolithic Architecture

## Student Details
- **SRN:** PES1UG23CS688  
- **Course:** Cloud Computing  
- **Lab:** CC Lab 2  



## Aim
The aim of this lab is to understand how a **monolithic application** works and to observe its drawbacks such as **single point of failure** and **performance issues**. The lab also demonstrates how performance can be improved using basic optimization and load testing.



## Description
In this lab, a fest management application was built using **FastAPI** and **SQLite**.  
All features like login, events, my-events, and checkout are part of a **single application**, which makes it a monolithic architecture.

The application includes:
- User registration and login
- Viewing available events
- Registering for events
- Viewing registered events
- Checkout and total fee calculation



## Tools & Technologies Used
- Python  
- FastAPI  
- SQLite  
- Jinja2 Templates  
- Locust (for load testing)



## What Was Done in the Lab
1. Ran the monolithic application successfully.
2. Verified that all features work from a single codebase.
3. Introduced an intentional bug in the checkout module to show that a single error can crash the entire application.
4. Fixed the bug and verified that the application works again.
5. Performed load testing using Locust on:
   - `/checkout`
   - `/events`
   - `/my-events`
6. Observed performance bottlenecks due to inefficient logic.
7. Optimized the code by removing unnecessary loops.
8. Compared performance before and after optimization.



## Screenshots
The following screenshots were captured as part of the lab:
- **SS1** – Events page loaded
- **SS2** – Application crash (monolithic failure)
- **SS3** – Checkout working after fix
- **SS4–SS5** – Checkout load testing (before & after optimization)
- **SS6–SS7** – Events load testing (before & after optimization)
- **SS8–SS9** – My-events load testing (before & after optimization)



## Observations
- A bug in one module affected the entire application.
- Performance was slow when inefficient loops were present.
- After optimization, response time improved and failures were reduced.
- This shows why monolithic systems are harder to scale and maintain.



## Conclusion
This lab helped in understanding the working of **monolithic architecture** and its limitations.  
While monolithic applications are simple to build, they suffer from performance and reliability issues as the application grows. Load testing and optimization helped in improving performance, showing the importance of efficient code design.


