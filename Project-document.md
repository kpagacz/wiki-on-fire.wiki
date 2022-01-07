### 1. Requirements for the devel environment
* Express.js
* Javascript
* docker engine
* docker-compose
* login into Github Container Registry
* nginx
* Vue.js
* Axios
* Sequelize ORM

Other requirements can be found in the files:
* backend - https://github.com/kpagacz/wiki-on-fire/blob/main/giddy-banana/package.json
* frontend - https://github.com/kpagacz/wiki-on-fire/blob/main/frontend/package.json

***

### 2. How to setup the devel environment

### _How to build backend:_
Run any shell (for example Powershell) as administrator, navigate to the repository (directiry giddy-banana) and run command:
* npm install
* npm run dev


### _How to build frontend:_
Run any shell (for example Powershell) as administrator, navigate to the repository (directory frontend) and run command:
* npm install
* npm run serve

***
### 3. How to launch the devel environment

### _How to run backend:_
Run any shell (for example Powershell) as administrator, navigate to the repository (directory giddy-banana) and run command:
* npm install
* npm run dev


### _How to run frontend:_
Run any shell (for example Powershell) as administrator, navigate to the repository (directory frontend) and run command:
* npm install
* npm run serve

***

### 4. What tools we use for development
4.1. Source-code editors
* **VSCode**
* **Atom**




4.2. Documentation + graphical presentation of the project plan
* **Stoplight**    
> _("a collaborative API design platform that integrates seamlessly into your existing workflows to enable all stakeholders working with APIs to be more productive")_
* **Miro**        
> _("Miro is the online collaborative whiteboard platform that enables distributed teams to work effectively together, from brainstorming with digital sticky notes to planning and managing agile workflows")_
* **Figma**
> _("Figma is an interface design application for team-based collaborative design projects")_




4.3. Tools for working with database
* **MySQL Workbench**
> _("visual tool for database architects, developers, and DB Administrators")_
* **SQL Developer Data Modeler**     
> _("free graphical tool that enhances productivity and simplifies data modeling tasks")_




4.4. Other
* **Docker**
> _("open platform for developing, shipping, and running applications. Docker enables you to separate your applications from your infrastructure so you can deliver software quickly")_
* **Amazon Web Services** 
> _(secure cloud services platform)_


***

### 5. Backlog

Link to backlog:
https://github.com/kpagacz/wiki-on-fire/projects/1     

   
**Backlog refers to the list of functionalities that the product should contain.**
In the backlog of our project we have information about "to do" tasks. These are tasks that each project participant can take to perform. Moreover, we have columns with tasks with high, medium and low priority. We can also move tasks to the current sprint and done column.
***

### 6. How to create an issue
(it is one of several ways to do this)
* Under your repository name, click  "Issues".
* Click "New issue".

![1](https://user-images.githubusercontent.com/80545933/148401133-fa040e12-74e6-49c1-b8ac-1ad5e12d0fe7.png)

* Type a title and description for your issue.

![2](https://user-images.githubusercontent.com/80545933/148402415-8a61ca25-d8dc-475d-95d2-fe4cef74e4a8.PNG)

* If you're a project collaborator, you can assign the issue to someone, add it to a project board, associate it with a milestone, or apply a label.

![3](https://user-images.githubusercontent.com/80545933/148402731-ee780487-80c2-4aa0-be5e-230af8479080.PNG)

* At the end, click "Submit new issue".

![4](https://user-images.githubusercontent.com/80545933/148403418-a0beed65-9f16-45ee-b506-103c6a4b0da6.PNG)


***
### 7. How to create a pull request
* being on your branch you have to commit the changes   
  `$ git commit -m "Adding a test file to <your_branch>"`

* you have to push your local changes   
  `$ git push -u origin <your_branch>`

* once you push the changes to your repo, the "Compare & pull request" button will appear in GitHub. Click it.    

  (you can't create pull requests directly to a repo unless you are a collaborator)        
![5](https://user-images.githubusercontent.com/80545933/148418339-76bfe55c-452a-4d18-a9a8-0ac0370260fb.PNG)

* open a pull request by clicking the "Create pull request" button   

***
### 8. Guidelines we use for development

Suggestion for describing commits:
   * [add] new feature
   * [refactor] code change without changing functionality
   * [remove]
   * [fix] fixing some problem
   * [change] change the current functionality


      
8.1. frontend
* Style guide - https://www.figma.com/file/7s6au8x81kMz1EvimT8PTF/Team-project-Layouts?node-id=0%3A1
* CSS class naming - http://getbem.com/introduction/?fbclid=IwAR3OeYKRmAt9cYV_tRjmNSfVKDdPFXieaQqAIOT3la2cdIUng9f_TD8vJ40


8.2. backend
* ESLint - _linting utility (formatting rules from_ `eslint-config-google`_)_
* prettier configuration - _we use it to format code and docstring_
