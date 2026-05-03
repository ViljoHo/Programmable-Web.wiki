# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
The client application is a web-based UI where people can browser, submit and manage reports about local issues. The goal of the application is to provide a simple webpage for users to fill out reports and to display a feed of community issues so users can see and interact with (upvote and comment) what others have reported.

Users would like to use this application because it gives an accessible webpage to see different community issues and report new problems without needing any technical knowledge. Users can easily vote on issues or add comments directly from the browser to get things fixed faster.

The client application uses the RESTful (issue) API to save and load its information. The client uses the API to:
- Authenticate: Log users into the web interface or register new accounts
- Load information: Get the list of reports, categories, comments, and upvotes to display them on the screen.
- Save information: Send the new reports, comments, and upvotes that users create on the webpage to be saved in the API
- Edit information: Users can edit their own reports, remove upvotes or their comments.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---
<img width="297" height="776" alt="use-cases-diagram" src="https://github.com/user-attachments/assets/5a364cb4-1062-4883-b81a-0e5b842ccf1f" />


**1. Authenticate**
-   Log in:  (`GET /api/users/<user>/`)
-   Register account: (`POST /api/users/`)

**2. Load information**
-   Display reports:  (`GET /api/reports/`),  (`GET /api/reports/<report>/`)
-   Display categories:  (`GET /api/report-types/`)
-   Display comments:  (`GET /api/reports/<report>/`)
-   Display upvotes:  (`GET /api/reports/<report>/`)

**3. Save information**
-   Save new report:  (`POST /api/reports/`)
-   Save new comment:  (`POST /api/reports/<report>/comments/`)
-   Save upvote:  (`POST /api/reports/<report>/upvote/<user>/`)

**4. Edit information**
-   Edit own report:  (`PUT /api/reports/<report>/`)
-   Remove comment:  (`DELETE /api/comments/<comment>/`)
-   Remove upvote:  (`DELETE /api/reports/<report>/upvote/<user>/`)

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://zapier.com/blog/best-wireframe-tools/">https://zapier.com/blog/best-wireframe-tools/</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---
[Issue-Client-GUI-layout-v3.pdf](https://github.com/user-attachments/files/27135051/Issue-Client-GUI-layout-v3.pdf)


---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

</bloquote>

</details>

---

<img width="481" height="336" alt="screen-workflow" src="https://github.com/user-attachments/assets/50d2a85b-6867-4434-9706-9eb97035b808" />

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

---


# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---

Our auxiliary service calculates an urgency score for each report which represents how urgent each issue report is. The service is implemented as a gRPC server. Each time a new report is posted to the main issue server, the main server calls a function on the RPC server with the reports as a parameter. The main calculation is done on the RPC server and when the calculations are done the new urgency scores are sent back to the main server, which the main server then updates in the database. The urgency score is calculated based on the timestamp, comment count and upvote count of the report.

---
### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

<img width="520" height="361" alt="soffice bin_MDcfkZRZBk" src="https://github.com/user-attachments/assets/a18c18c5-d37f-483a-8211-ae6b7a4ecc61" />

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---


# Use of AI

---

Gemini was used to help with grammar in Wiki.
Antigravity was used to add styles to the client based on the design pdf file.
Also Antigravity was used to add code documentation to client.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Implementation and planning of auxiliary service|Heikki Sulin|10h| 
|Design and implement auxiliary service, small fixes, wiki|Kimmo Leukkunen|10h| 
|Planning, implementation fixes and writing wiki|Kasperi Ervasti|9h| 
|Planning, implementation and deploying of the client|Viljo Holma|26h| 
|||| 