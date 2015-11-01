# Sprint Report 2

## Progress Reflection: 

Reflect on the progress of the team to date. Where are things going particularly well? What lessons have been learned so far? What has been accomplished?

We have made a lot of progress in getting our core features working. A user is able to create an account, create orders and have them saved to the database, have those orders viewable in their current orders page, and drivers are able to view the current open orders. We got rid of MapKit and added Google Maps and that is working better for various reasons. It is looks better, and has a better API library that is more friendly to developers. 
We decided that our program would look and be easier to use if we disbanded our original Tab Bar Controller and switched to a Side Swipe / Drawer Menu. 

## Problems Encountered: Comment on any significant problems with technical progress or group management. Have there been any substantial changes made to effort estimation and why?

As we got deeper into the details of our project it became harder to manage and keep track of who is working on what. We solved this issue by using a Kanban board. The board allows us to show what is ready to be worked on, what is currently being worked on, and what is finished. Additionally we were able to assign tasks to individuals so we could see who was working on what parts.

Another issue we encountered as the frameworks and dependencies began to add up was portability of the project. Often times using XCodes built in Git did not properly commit / push all of the necessary frameworks required to build the project. The solution to this was to not use XCodes git when adding additional frameworks, but rather use the standard command line version. 


## Projected Progress: What changes to the backlog or team assignments need to be made (if any) to for the next sprint?

Update of burn down chart: Update your burn-down chart according to the progress made and new effort estimates that you can make after the most recent experiences. Conclude the overall status of the project and adjust the product backlog accordingly.
Conclusion: Brief overview of the status of the group and project overall.


# Sprint Report 1


## Progress Reflection: 
Our team is making good progress so far. We have created the frameworks of our user interface that both customers and drivers will be navigating. We have also integrated a Parse backend to allow users to create accounts and store data about their accounts within the Parse database. We still need to do some fine tuning in regards to integrating with Facebook and Twitter because currently the Facebook option is giving some errors(yet still works) so we will need to troubleshoot the cause of those.


## Problems Encountered:
One of the largest and most consistent problems that our team seems to encounter has to deal with the newness of doing our project in Swift 2. Most of the error messages and warnings that we are receiving from XCode 7 are brand new warnings and error messages that have never been seen before. However, it is exciting to be using such new technology and to be the developers experiencing these problems first hand. 

## Projected Progress: 
The next sprint we hope to get a lot accomplished. Within the next sprint we will be focusing on allowing a customer to create and add an order, and allow for it to show up within a drivers available jobs. We will need to implement restrictions such as a distance of jobs that appear, and  that only one driver is able to accept one job.
What changes to the backlog or team assignments need to be made (if any) to for the next sprint?


## Conclusion: 
Overall our project is coming along well. There have been some unexpected struggles, but also some unexpected victories. It seems that we were able to accurately estimate the amount of work hours required for Sprint 1 results, and hope that time management transfers over through this next sprint as well. 