 
### **1. Roles :**
 
**Terms**

Administrator : An authenticated user, who is given specific permissions for managing and controlling the system. He will be able to see all the communities available in the system and the interaction between the entities of each communities in the system.
**Anonymous User** : Anonymous user can view content and read discussions about it.
**Basic User** : An authenticated user, who can comment on any content and rate it. By doing this he akes part in the reputation gaining process.
**Author** : An authenticated user, who creates new content and makes change to any content in the community.
**Editor** : An authenticated user of the system, who reviews the content created by the author, makes more changes, or rejects it. He sends a request to the reviewer for publishing it.
**Reviewer** : An authenticated user of the system, who publishes, deletes, or revises any content.
**Content Manager** : An authenticated user who manages different content types.
 
 
### **2. Content Publishing System Workflow**
 
The workflow defines the states of a node, from its 'Create' state to its finally 'Publish'
state. The roles that take part in the workflow, are authenticated users of the system.
These users can create, update, or delete a content based on the permissions provided to
them.
Given below is a description of the workflow, and its entities required for creating an
efficient workflow in the system.
Transition States: ​ The workflow requires sets of transition for maintaining the state of a
content in the system. From its state of 'Create' ​ to 'Publish', a content goes through a
number of states, until it gets published.

**Create** : This state indicates creation of a content
**Draft**  : This state saves the content in draft mode.
**Request Review** : Changing the state to Request Review, sends a request to the editor for reviewing.
**Publishable** : Changing the state to Publishable, sends a request to the reviewer for publishing the content.
**Publish** : It publishes the content. This state is set by the reviewer.
