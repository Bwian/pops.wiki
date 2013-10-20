User Stories are used in agile software development methodologies to capture user requirements in a simple, concise fashion.  The template below is used as the basis of user stories which describe the functionality of the system being developed.  Each "user story" wiki page should be linked to the issue which tracks its implementation, so an issue should be logged with the same title as the wiki page and tagged with the _User story_ tag.    

Once copied into a new wiki page, the following changes need to be made:
#### Title
The title is a short description which uniquely identifies the story.

#### Card
Originally, user stories were written on index cards and ceremonially burnt at the end of the development cycle!  They are simple, one-line descriptions which usually take the form "As a _role_, I want _goal/desire_ so that _benefit_."  e.g. As a user I want to search for patients using their Medicare number so that I don’t have to look through a large list of names.
* change _role_ to one of the [actors](Actors-for-User-Stories) - user, manager, accounts officer or administrator
* change _goal/desire_ to describe the functionality required
* change _benefit_ to describe the benefit implementing the _goal_ could have.  This section is not always necessary but can be useful in clarifying the user's intent.
* replace the _x_ in _../issues/x_ with the issue number.  This links the user story to the issue which tracks its implementation.

#### Conversation    
The one-line user story on the card is intended as a reminder for the developer to have a conversation with the user about how the story should be implemented.  Record any implementation notes arising from this conversation in this section.  Be careful that the story doesn't get too big - ideally it should be Independent, Negotiable, Valuable, Estimable, Small, and Testable.  [This blog entry](http://www.richardlawrence.info/2009/10/28/patterns-for-splitting-user-stories/) has some useful suggestions for splitting user stories.    

#### Confirmation
This section describes the workflow to be used in testing this story's implementation from the point of view of the story's actor.    

***

Copy the following section and paste it into the body of a new User Story wiki page.
    
    #### Card
    **As a <role>, I want <goal/desire> so that <benefit>**

    This user story is implemented under [this issue.](../issues/x)
    
    Related User Stories:
    * [User Story wiki page](../wiki/User-Story) - remove if not needed 
    
    #### Conversation
    Replace this text with implementation notes 
    
    #### Questions
    1. _This is the question?_  Answer here ...

    #### Confirmation
    Replace this text with descriptions of workflows for testing

Copy the following section and paste it into the issue used to track implementation of this user story, replacing "User Story" with the page title.  Note that in the wiki path, spaces must be replaced with dashes.

    See [User Story](../wiki/User-Story) for implementation notes.

    Record answers to questions in implementation notes.