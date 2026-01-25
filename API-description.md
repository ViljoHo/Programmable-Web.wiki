# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: This API provides functionality for locating and reporting various types of issues for both general users and organizations responsible for handling them. Anyone can use the API to access information about recent issue reports, including the issue category, description, location, time of observation, status, and an optional image.

The API supports different user roles: a basic user role and an organization role with higher privileges. Basic users can submit new issue reports, leave comments, and vote on existing issues. The voting feature serves as an indicator for responsible organizations to help prioritize which issues should be addressed first.

Users representing responsible organizations can update existing reports, for example by marking an issue as resolved.

This API could be integrated as part of a larger organization’s website or service, such as a city’s official website. For example, an organization’s site could include a dedicated “Report an Issue” page that utilizes this API alongside other content.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

The API allows users to report issues, such as potholes or infrastructure damage, by creating reports. Each report is directly linked to the user who submitted it and is categorized by a specific report type to define the nature of the problem. Other participants can interact with these submissions through comments linked to the user, or by providing upvotes to a report to signal its importance or validity.

Resource relation diagram:

<img width="491" height="238" alt="ResourceRelationDiagram" src="https://github.com/user-attachments/assets/82c302d0-bf47-4544-ad38-fe3595122658" />

---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

A possible client for our API could be any city that does not yet have a problem reporting system implemented on their website or possibly a mobile app for more convenient user access.

The front-end would have a sign-in form that uses our API, and a form for users to fill with information required for a problem report. When the user submits the form, the information is sent to the API and stored into a database. The front-end would then allow users to view submitted reports as a list or on a map by fetching them from the API. Users can comment on submitted reports, and also upvote reports they consider to be critical. Reports with a higher amount of votes will be prioritized by the city for fixing. The upvoting action is another call to our API, as is the action of marking a problem as being fixed, which requires admin access.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---
API link: https://wiki.open311.org/GeoReport_v2/

The GeoReport API v2 allows viewing and reporting issues which government entities like cities are responsible for addressing. The API consists of two main kinds of resources: services and service requests, but some servers that can’t generate a realtime service request may also rely on a token resource. In total there are six methods used to interact with these resources: GET services, GET a service definition (a specific service_code id), POST a request, GET requests, GET a request (a specific service_request_id). In other words, clients can make service requests and read other service requests. 

According to the wiki: "The Open311 API is a RESTful service". The API uses HTTP requests and each type of data is accessed through distinct endpoints. It also doesn't really use hypermedia. This is why we classify it as CRUD REST.

Client link: https://palautteet.hel.fi/

In the feedback reporting system of Helsinki, users can send feedback, suggestions or questions about the city's activities or services. The system uses the API to store and retrieve the saved feedback data from the database. This data includes geographic location information that is used to show issues on the website’s map.

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Writing report|Kasperi Ervasti|6h|
|Writing report|Viljo Holma|6h| 
|Writing report|Kimmo Leukkunen|4.75h| 
|Writing report|Heikku Sulin|1h| 
|||| 