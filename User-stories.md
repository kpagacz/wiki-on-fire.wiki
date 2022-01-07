### Display a list of the most viewed and edited articles
* Priority: 10
* Workload: 10
* User history: 
  > As a user, I want to see the most viewed and edited Wikipedia articles so I can read them.
* Acceptance criteria:
  * Functional criteria:
      * Can only the logged in user have access to the list?
      * Will the list be updated daily?
  * Non-functional criteria:
      * Is the look in line with our concept on Figma?
* Test scenarios:
  * **Scenario 1:** Correct display of the list.
      * Assuming that the user has an account and is logged in, after entering the home page, he will see a list of the most popular articles. An article can be selected and the user will be redirected to the original page of the article.
  * **Scenario 2:** Incorrect display of the list.
      * If the list is loaded incorrectly, it will not be displayed.

### Interactions with other users
* Priority: 7
* Workload: 10
* User history:
  > As a user, I want to be able to comment on articles, rate them and send private messages to create an integrated community.
* Acceptance criteria:
  * Functional criteria:
    * Only logged in users have access to it?
    * Will the comment or message date and time be kept?
    * Can I post images in comments or private messages?
  * Non-functional criteria:
    * Is the appearance of ratings, comments and private messages in line with our idea on Figma?
* Test scenarios:
  * **Scenario 1:** Correct posting a comment under the article.
      * If the user wants to leave a comment under the article, he selects the appropriate comment button. A window will open where you can add a comment and confirm it. Upon successful submission, the user receives a message that the comment has been posted.
  * **Scenario 2:** Incorrect posting a comment under the article.
      * If publishing the comment is unsuccessful, for example, "Unable to connect to server", an error message appears on the screen.
  * **Scenario 3:** Correct rating the article.
      * Assuming that the user wants to positively rate the article, he can use the paw up icon for this purpose. When you click it, the number of positive ratings for the article will increase.
  * **Scenario 4:** Correct sending a private message.
      * If a user wants to write a private message to another user, he can use the private message window for this purpose. Here, he can select a new recipient or new recipients, and also select conversations that have already been created in the past to continue the conversation. After successfully sending, the user will get a message that the message has been sent.



### Content moderation
* Priority: 5
* Workload: 5
* User history:
  > As a moderator, I want to make sure that none of the users are posting anything inappropriate, e.g. adult content, etc. I want such content not to be made available for publication.
* Acceptance criteria:
  * Functional criteria:
    * Does the feature filter out most of the inappropriate data?
  * Non-functional criteria:
    * Does the feature put a heavy load on the server?
* Test scenarios:
  * **Scenario 1:** Correct moderate
    * If the user tries to insert something inappropriate, they'll get a message saying that publishing is not possible.
  * **Scenario 2:** Incorrect moderate
    * Moderation systems aren't 100% effective, so inappropriate content will be inserted if you bypass security features.