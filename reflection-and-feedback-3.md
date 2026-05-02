# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
---

Kimmo Leukkunen

---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

For the main API, I feel that the authentication is just weird. The user should not choose an API key for themselves as a login credential, and instead a username-password login should be used. This would then give the client a session cookie. Additionally, we could add more things to the database, like comment upvotes and replies, and edit date for reports.

The client application could have some minor UI tweaks done here and there, but on top of that we could implement map integration. We could make it so when you add a report, you have to choose a location for it on a map, and the name of that location would be fetched automatically. The accurate location would be stored as coordinates in the database, which could then be displayed on a map on the report page itself, and on a main map of all reports in the city.

The auxiliary service is currently used only for giving reports an urgency score with a simple mathematical formula. It could do a lot more work, including things like natural language processing, to estimate the real urgency of the report better. This would make it make more sense to have a separate service in the system. The activation of the scoring could also happen periodically or some other way, since currently it is only activated from new reports being posted, causing many reports to have outdated scores.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

There isn't much I would do differently, since we already changed a lot of things that we learned would be better done a different way. I guess one thing would be a better authentication system. But really, the system was implemented in the best way I know of so far, and I don't think I could at this moment make a better version of it. I was learning new things throughout making the project, after all. Of course the workflow would be different now that I know more about the architecture of API systems, but the end result would probably still be roughly the same.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

The first, most difficult part that comes to mind was planning how the auxiliary service should be communicated with. We chose RPC quite early on but then had several ideas for the specifics of that. It took us quite a while to come to a conclusion, and that included implementing and testing different options. The deployment of our system was also a bit difficult for me to grasp, but in the end I did understand most of it with help from my team.

The easiest part of the project was implementing the initial API with simple endpoints. It was the most straightforward process with simple database logic for each HTTP request. The endpoint tests were a bit more complex, but once some of them were made, the rest were simple.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

The course is totally fine as it is right now. I quite liked working on the project, even though this area of coding has never been my favorite, and even considering I had to learn most things independently online.

I can't think of anything specific to improve, really. The course was overall just good.

One very positive thing was the wiki usage for reports which made life a lot easier than on some other courses. That should definitely continue to be a thing in the future.

---

# Use of AI

**AI is forbidden in this section**
