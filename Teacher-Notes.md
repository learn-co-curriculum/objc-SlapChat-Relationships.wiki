Welcome to the objc-SlapChat-Relationships wiki!

* Reset simulator.
* Start by surveying lab.
    * check DataStore for managed object syntax, store coordinator, fetch request on Message

xcdatamodeld:
* created Recipient entity, add "name" "email" "phoneNumber" "twitterHandle" as strings
* switch to relationship mapper, create "messages <-->> recipient" relationship, change messages to "to many" (explain use of the plural in naming)

Prepare to regenerate managed object classes: createMessage needs to move into a category & import category into DataStore.

Generate Recipient class files. Group into "Managed Objects" folder.

Point out NSSet & custom entity names in relationship properties & setters. Warn about seeing "NSManagedObject" here

Run --> crash:
"2015-06-25 10:00:55.452 slapChat[58595:4712950] *** Terminating app due to uncaught exception 'NSInternalInconsistencyException', reason: 'This NSPersistentStoreCoordinator has no persistent stores (schema mismatch or migration failure).  It cannot perform a save operation.'"

What happened? We changed the data models from what's in the simulator. --> instead of migrating, reset the simulator

Run again --> just fine.


DataStore, 
* change "messages" array to "recipients" which will contain the messages.
* change fetchRequest to get recipients, sorter to "sortByName"
* add recipients to testData method, add messages to recipients.
* point out that "to one" relationships will get overwritten, cannot hold more than one object at a time.

Add FISRecipientsTableViewController class and insert into storyboard file to segue into MessagesTVC.

* set the reuseIdentifier to "recipientCell"
* write the "cellForRowAtIndexPath:" method

Run --> empty table view
* Not fetching data in the new VC
* add it to "ViewWillAppear"


Now it loads, but messages TVC is empty
* pass recipient forward in "prepareForSegue"
* changes messages TVC file to display an array of messages from the recipient.messages set
* show sorting of the messages set
