### WoF technological stack
* [Javascript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) - virtually the entirety of the application is written in Javascript
* [Express.js](https://expressjs.com) - we use express.js in the backend application to service the client application HTML requests. 
* [Docker](https://www.docker.com) and [docker-compose](https://docs.docker.com/compose/) - we use Docker container images to create a development environment and `docker compose` to orchestrate multiple containers.
* [Nginx](https://www.nginx.com) - we use Nginx as an HTTP server. It hosts the static files of the frontend application and routes the communication between the frontend and the backend application.
* [Vue.js](https://vuejs.org) - we use `Vue` as the framework of choice for creating a single page frontend application.
* [Axios](https://github.com/axios/axios) - we use Axios as our HTTP client, helping us create and service HTTP requests.
* [Sequelize](https://sequelize.org) - we use Sequelize as our Object-Relational Mapping framework. It helps us manage our data models and communicate with the SQL database.
* [Amazon AWS Cloudformation](https://aws.amazon.com/cloudformation/) - we use Amazon Cloudformation to store **Infrastructure as code**.

Other hard software dependencies can be found in the files:
* backend - https://github.com/kpagacz/wiki-on-fire/blob/main/giddy-banana/package.json
* frontend - https://github.com/kpagacz/wiki-on-fire/blob/main/frontend/package.json

***
### How to set up the devel environment

#### _How to build backend:_
Run any shell (for example Powershell) as administrator, navigate to the repository (directiry giddy-banana) and run command:
* npm install
* npm run dev


#### _How to build frontend:_
Run any shell (for example Powershell) as administrator, navigate to the repository (directory frontend) and run command:
* npm install
* npm run serve

***
### How to launch the devel environment

#### _How to run backend:_
Run any shell (for example Powershell) as administrator, navigate to the repository (directory giddy-banana) and run command:
* npm install
* npm run dev


#### _How to run frontend:_
Run any shell (for example Powershell) as administrator, navigate to the repository (directory frontend) and run command:
* npm install
* npm run serve

***
### What tools do we use for the development
#### Source-code editors
* **VSCode**
* **Atom**
#### Documentation + graphical presentation of the project plan
* **Stoplight**    
> _("a collaborative API design platform that integrates seamlessly into your existing workflows to enable all stakeholders working with APIs to be more productive")_
* **Miro**        
> _("Miro is the online collaborative whiteboard platform that enables distributed teams to work effectively together, from brainstorming with digital sticky notes to planning and managing agile workflows")_
* **Figma**
> _("Figma is an interface design application for team-based collaborative design projects")_
#### Tools for working with database
* **MySQL Workbench**
> _("visual tool for database architects, developers, and DB Administrators")_
* **SQL Developer Data Modeler**     
> _("free graphical tool that enhances productivity and simplifies data modeling tasks")_
#### Other
* **Docker**
> _("open platform for developing, shipping, and running applications. Docker enables you to separate your applications from your infrastructure so you can deliver software quickly")_
* **Amazon Web Services** 
> _(secure cloud services platform)_

***
### Modifying the AWS architecture
We use Amazon CloudFormation to store "Infrastructure as code" in the form of YAML files. Virtually the entirety of the application infrastructure is stored this way. For more information on how to start writing and modifying the resource, please refer to the exhaustive [Cloudformation documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html).

We extensively and exclusively used this documentation to create our application stack. We found that the specific resource and property types pages extremely useful (https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html). For example, here is the documentation for a [VPC resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ec2-vpc.html).

Please refer to the [wiki page about our AWS architecture](https://github.com/kpagacz/wiki-on-fire/wiki/Amazon-AWS-architecture) if you want to know more about the specifics of the WoF setup.

***
### Backlog

Link to the backlog:
https://github.com/kpagacz/wiki-on-fire/projects/1     

**Backlog refers to the list of functionalities that the product should contain.**
In the backlog of our project, we have information about "to do" tasks. These are tasks that each project participant can take to perform. Moreover, we have columns with tasks with high, medium and low priority. We can also move tasks to the current sprint and done column.
***

### How to create an issue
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
### How to create a pull request
This short guide reiterates steps included in the excellent [GitHub flow article](https://docs.github.com/en/get-started/quickstart/github-flow#following-github-flow). You can first read the article and then come back here to make sure you understand all the steps.
* [create a fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo) of this repository and a new branch on your fork
* being on your branch you have to commit the changes   
  `$ git commit -m "Adding a test file to <your_branch>"`
* you have to push your local changes   
  `$ git push -u origin <your_branch>`
* once you push the changes to your repo, the "Compare & pull request" button will appear in GitHub. Click it.    
  (you can't create pull requests directly to a repo unless you are a collaborator)        
![5](https://user-images.githubusercontent.com/80545933/148418339-76bfe55c-452a-4d18-a9a8-0ac0370260fb.PNG)
* open a pull request by clicking the "Create pull request" button   

***
### Code formatting and styling guides we use for development
Suggestion for describing commits:
   * [add] new feature
   * [refactor] code change without changing functionality
   * [remove]
   * [fix] fixing some problem
   * [change] change the current functionality

#### frontend
* Style guide - https://www.figma.com/file/7s6au8x81kMz1EvimT8PTF/Team-project-Layouts?node-id=0%3A1
* CSS class naming - http://getbem.com/introduction/?fbclid=IwAR3OeYKRmAt9cYV_tRjmNSfVKDdPFXieaQqAIOT3la2cdIUng9f_TD8vJ40

#### backend
* ESLint - _linting utility (formatting rules from_ `eslint-config-google`_)_
* prettier configuration - _we use it to format code and docstring_



***

### Short description of each piece of the application

Wiki On Fire is an application that allows you to quickly and easily browse the hottest Wikipedia articles. With a minimalist and simple design, users can enjoy discovering interesting articles. To get the most visited, most edited articles, we communicate with the MediaWiki API. In addition to the basic activities related to managing the user's account (such as changing the password, email address, deleting and creating an account), user can also create and name "playlists" with favorite articles. It will also be possible to add "like it" and comments to each article. 
In the future, we would also like to introduce functionality that allows users to recommend the most interesting articles.

### Links to useful books and resources

* [Sequelize API reference](https://sequelize.org/master/identifiers.html) and [manual](https://sequelize.org/master/manual/getting-started.html)
* [Express.js API reference](https://expressjs.com/en/api.html)
* https://docs.microsoft.com/pl-pl/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package
* https://www.callicoder.com/node-js-express-mongodb-restful-crud-api-tutorial/
* https://solutionchaser.com/proste-restowe-api-nodejs/
* https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/routes
* https://www.bezkoder.com/sequelize-associate-many-to-many/
* https://dev.to/danoseun/how-to-edit-existing-model-in-sequelize-orm-4jie
* https://jasonwatmore.com/post/2019/12/14/vuejs-nodejs-on-aws-how-to-deploy-a-mevn-stack-app-to-amazon-ec2
* https://www.udemy.com/course/vuejs-2-the-complete-guide/
* https://v3.vuejs.org/guide/introduction.html

* "Modelowanie danych" - Sharon Allen
* "Praktyczny kurs SQL. Wydanie II" - Danuta Mendrala, Marcin Szeliga

