# Sprint Report 2

## Progress Reflection: 

Reflect on the progress of the team to date. Where are things going particularly well? What lessons have been learned so far? What has been accomplished?

We have made a lot of progress in getting our core features working. A user is able to create an account, create orders and have them saved to the database, have those orders viewable in their current orders page, and drivers are able to view the current open orders. We got rid of MapKit and added Google Maps and that is working better for various reasons. It is looks better, and has a better API library that is more friendly to developers. 
We decided that our program would look and be easier to use if we disbanded our original Tab Bar Controller and switched to a Side Swipe / Drawer Menu. 

## Problems Encountered: 

As we got deeper into the details of our project it became harder to manage and keep track of who is working on what. We solved this issue by using a Kanban board. The board allows us to show what is ready to be worked on, what is currently being worked on, and what is finished. Additionally we were able to assign tasks to individuals so we could see who was working on what parts.

Another issue we encountered as the frameworks and dependencies began to add up was portability of the project. Often times using XCodes built in Git did not properly commit / push all of the necessary frameworks required to build the project. The solution to this was to not use XCodes git when adding additional frameworks, but rather use the standard command line version. 


## Projected Progress: What changes to the backlog or team assignments need to be made (if any) to for the next sprint?

We have decided to remove GPS tracking of orders from the backlog.  We figure that drivers will be using their own dedicated maps app on their iPhone for navigation.  Our map functionality will be mainly for the customer to find open places to order from, and grabbing the pick-up and drop-off locations for the order submission.  This puts less burden on us to recreate all of the functionality that is in a maps application, which all users already have on their phone.  Users don't need two of the same apps on their device, so this allows us to slim down our application.

Update of burn down chart: Update your burn-down chart according to the progress made and new effort estimates that you can make after the most recent experiences. Conclude the overall status of the project and adjust the product backlog accordingly.
Conclusion: Brief overview of the status of the group and project overall.
The past two weeks, we have all become more familiar with xcode and how to build interfaces.  As a result, we have made some positive strides with the interface and some of the functionality of our application. 

Whats left to work on:
Finish places finder on home page. 
Look, feel, color of application.
Notifications.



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