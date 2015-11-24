Both of the applications (Wilma and Wilma Message Search) provide data about their actual load and other information. These data are available on both UIs.

## Wilma - load information
Wilma provides the size information about its 2 queues, the count of deleted files of the last cleaning process and the count of logged message files.
The direct URL of this information is `http://wilmaurl:port/config/public/actualload`, and the answer will be a JSON object. This information is available for everyone.

```
{
   "deletedFilesCount":<number_of_deleted_files_during_the_last_cleanup_event>,
   "countOfMessages":<count_of_messages_in_message_folder>,
   "responseQueueSize":<size_of_response_queue, 0 is the lowest>,
   "loggerQueueSize":<size_of_logger_queue, 0 is the lowest>
}
```

#### Where are these on the UI?

*   deletedFilesCount and countOfMessages are located on the Message Logs page.
*   loggerQueueSize and responseQueueSize are located on the Wilma Application Log page.

***
## Wilma Message Search - load information

Wilma Message Search provides the size information of communication queue.
The direct URL of this information is `http://message-searchurl:port/loadinformation`, and the answer will be a JSON object.
```
{
   "loadInformation":<size_of_communication_queue, 0 is the lowest>
}
```
This information is located on the Application Log page of Wilma Message Search application.

* * *

## Monitoring status

Based on the information above, it is possible to see what is happening within Wilma and Wilma Message Search. See an example picture that was generated with Consul/Graphana solution (conuntOfMessages, deletedFilesCount on the right axis, other items on the left axis):
![Wilma stats](http://epam.github.io/Wilma/wikiimages/wilma_stats.png)