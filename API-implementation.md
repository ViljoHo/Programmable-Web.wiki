# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource Name       | URL          | Description          | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|ReportTypeCollection| /api/report-types/|Resource for listing and creating report types.|GET,POST|x|
|ReportTypeItem| /api/report-types/{report_type_id}/|Resource for editing or deleting a specific report type|PUT, DELETE|x|
|ReportCollection| /api/reports/?user_id=<user_id>|Resource for listing and creating reports|GET, POST|x|
|ReportItem| /api/reports/{report_id}/|Resource for getting, editing, and deleting a specific report|GET, PUT, DELETE|x|
|ReportUpvote| /api/reports/{report_id}/upvote/ |Resource for creating and deleting upvote for a specific report|POST, DELETE|x|
|CommentCollection| /api/reports/{report_id}/comments/|Resource for creating commment for a specific report|POST|x|
|CommentItem| /api/comments/{comment_id}/|Resource for deleting a specific comment|DELETE|x|
|UserCollection| /api/users/|Resource for listing and creating users|GET, POST|x|
|UserItem| /api/users/{user_id}/|Resource for deleting a specific user|DELETE|x|

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---

:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

The tests are focused on HTTP responses, making sure that each request gets the right response. These tests have helped identify various minor issues with our resources, where they would not respond as expected.

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

:pencil2: *Write your text here*

**Addressability:** We have created resources that are needed to manage and get information from our API. The different resources were listed above. As an example, a report can be shared with `/api/reports/{report_id}/` and other users can view the report via this URI.

**Uniform interface:** All our resources use a combination of GET, PUT, POST and DELETE methods. It is clear which method does what and each method has the same function across different resources. For example, regardless of resource, GET returns a JSON dictionary representation of an object or a list of objects.

**Statelessness:** Requests made to the API work based on object ids, not internal states or logic. For example GET requests always respond the same way when done in succession, unless a different request like POST is made.

**Connectedness:** The API database has been designed with connections in mind. Connections work with foreign keys, for example each report has a connection to the user that created the report, the user can be found on the report via the user_id foreign key. When a GET request is sent for a report the name of the user is listed in the JSON response.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: *Write your text here*

For each resource that requires an object to be referenced in the URLs we created a converter for. All converters use the ID of the object so all references to objects in the URL are object IDs. This makes the URLs somewhat cryptic since IDs do not hold any information about the object itself unlike for example a name, but it does mean there can be objects with the same name while still having unique URLs. We created converters for report types, reports, comments and users.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: *Write your text here*

We created JSON schemas for report types, reports, comments and users. Each schema is very close to the database constraints excluding some nullable values since, for example, even if a report can exist without an original poster it should not be posted without one.

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *Write your text here*

Authentication is implemented with API keys. A client includes its key in the Issue-Api-Key request header, the server hashes the received value and compares it with the stored hash in the database. The API uses 'require_api_key' for any authenticated user, 'require_admin' for admin-only operations, and 'require_owner_or_admin' for operations that should only be allowed to the creator of a resource or to an admin.

User API keys are provided during user creation and admin API keys are generated by the server admins. Admin users are created with a command line Cli-command (create-admin-user).


### ReportTypeCollection:

GET /api/report-types/: No authentication required. Report types are public data. Any client can read them.

POST /api/report-types/: Admin API key required. Report types is a list of options users can choose from when creating a report. Only admins can create them.

### ReportTypeItem:

PUT /api/report-types/{report_type_id}/: Admin API key required. Report types is a list of options users can choose from when creating a report. Only admins can edit them.

DELETE /api/report-types/{report_type_id}/: Admin API key required. Report types is a list of options users can choose from when creating a report. Only admins can delete them.

### ReportCollection:

GET /api/reports/: No API key required. Reports are publicly available information.

POST /api/reports/: API key required. A report has an author (user) which is connected to a key.

### ReportItem:

GET /api/reports/{report_id}/: No API key required. Reports are publicly available information.

PUT /api/reports/{report_id}/: Admin or report owner API key required. To edit a report you must be the original poster or an admin.

DELETE /api/reports/{report_id}>/: Admin or report owner API key required. To delete a report you must be the original poster or an admin

### ReportUpvote:

POST /api/reports/{report_id}/upvote/: API key required. Upvotes are tied to the user whose API key was used for the POST request.

DELETE /api/reports/{report_id}/upvote/: API key required. Users can only delete their own upvotes, as there are no URIs for upvotes.

### CommentCollection:

POST /api/reports/{report_id}/comments/: API key required. A comment must have an original poster (user), which is connected to a key.

### CommentItem:

DELETE /api/comments/{comment_id}/: Admin or comment owner API key required. Must be the original poster (user) or an admin to delete a comment.

### UserCollection:

GET /api/users/: Admin API key required. List of all users doesn't need to be publicly available.

POST /api/users/: No API key required. Anyone should be able to create a user for themselves.

### UserItem:

DELETE /api/users/{user_id}/: Admin or user owner API key required. Only an admin or the owner of a user should be able to delete.


Plan: API keys will be distributed by a separate account management service outside this API. When a user account is created that service will generate a new key and send it to this API for storage and authentication. Admin keys will be issued manually to trusted organization users.

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

ChatGPT was used for helping translate some text from Finnish to English.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Implementation and writing report|Kasperi Ervasti|18.5h| 
|Implementation and writing report|Heikki Sulin|13.5h|
|Implementation and writing report|Viljo Holma|11h| 
|Implementation and writing report|Kimmo Leukkunen|13h| 


