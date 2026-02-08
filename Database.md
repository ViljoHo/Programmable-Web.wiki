# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

### User
User in the system who can submit reports, comment on issues, and upvote reports.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|||Primary Key, Auto-increment|Reports, Comments, Upvotes|
|name|String|Non-empty, max 32 chars|Username|Unique, Not Null||

### ReportType
Categories for different types of reports (Pothole, Power Outage, etc.).
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|||Primary Key, Auto-increment|Reports|
|name|String|Non-empty, max 32 chars|Report type|Unique, Not Null||
|description|String|Max 128 chars||Optional||

### Report
Report submitted by a user, containing description, location, and type of issue.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|||Primary Key, Auto-increment|Comments, Upvotes|
|timestamp|DateTime|UTC timestamp|When the report was created|Not Null, Default current time||
|user_id|Integer|Foreign Key to User|Report submitter|Nullable|Foreign Key to User|
|type|Integer|Foreign Key to ReportType|Report type|Nullable|Foreign Key to ReportType|
|description|String|Non-empty, max 128 chars||Not Null||
|location|String|Non-empty, max 64 chars|Geographic location|Not Null||

### Comment
Comment posted by a user on a report.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|||Primary Key, Auto-increment||
|timestamp|DateTime|UTC timestamp|When the comment was created|Not Null, Default current time||
|report_id|Integer|Foreign Key to Report|Related report|Not Null|Foreign Key to Report|
|user_id|Integer|Foreign Key to User|Comment author|Nullable|Foreign Key to User|
|text|String|Non-empty, max 128 chars|Comment content|Not Null||

### Upvote
Upvotes on reports by users.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|||Primary Key, Auto-increment||
|report_id|Integer|Foreign Key to Report|Voted report|Not Null|Foreign Key to Report|
|user_id|Integer|Foreign Key to User|Voter|Nullable|Foreign Key to User|

### ApiKey
API keys for users.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|||Primary Key, Auto-increment||
|user_id|Integer|Foreign Key to User||Not Null|Foreign Key to User|
|key|String|Max 32 chars|Hashed API key|Unique, Not Null||
|admin|Boolean|||Default False||

<img width="1035" height="699" alt="pwp-db-relations" src="https://github.com/user-attachments/assets/5425afc2-7ee3-4b29-8557-671ef5f72ee4" />



---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI

---

Small code snippets using ChatGPT and Gemini. ChatGPT was also used to assist creating markdown database tables for this documentation.

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Implementing database|Kasperi Ervasti|3h|
|Implementing database|Kimmo Leukkunen|3h| 
|Implementing database|Heikki Sulin|3h|
|Writing documentation|Viljo Holma|3h|
|Writing documentation|Kasperi Ervasti|3h|
|Writing documentation|Kimmo Leukkunen|3h| 
|Writing documentation|Heikki Sulin|3h|