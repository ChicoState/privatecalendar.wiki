# Phase III: Usability Evaluation

## Methods
Our team will conduct a formative usability test of our private calendar [prototype](https://www.figma.com/proto/xMo4Wbkd4OYxBLOIuMEWIM/Prototype?node-id=2008-274&starting-point-node-id=2008%3A274&t=ni8bFXSlr9of4d2b-1) in order to determine the efficiency and learnability of our application and discover any potential drawbacks that might affect user experience. We have finalized a protocol where we will invite **n = 6** participants to perform specific tasks using our prototype. We will not be using the think-aloud protocol so our users can focus solely on completing the tasks.

We will begin by gathering background information from participants to gauge our demographic. We will then ask participants questions related to the tasks and gather feedback in order to locate areas of improvement in our application. This is our finalized protocol.

---

**Background**

Please answer the following questions based on your experience using calendar applications. Be descriptive.

- What calendar applications have you used before?
- How often do you use calendar applications? (Daily, Weekly, Monthly, Yearly)
- What kind of information (if you feel comfortable) do you want to be kept the most private in a calendar application?
- What features do you find satisfying in other calendar applications?
- What aspects or features of other calendar applications do you find redundant or annoying to use?
- Do you use your calendar for personal needs, professional needs, or both?

---

**Tasks**

**Task 0**
Create a user account and then log in to the account.

**Evaluation Questions:**
- On a scale from 1 to 5 (1 = *Very Difficult*, 5 = *Very Easy*), how would you rate completing this task on this prototype? Why?
- On a scale from 1 to 5 (1 = *Very Dissatisfied*, 5 = *Very Satisfied*), how would you rate completing this task on this prototype? Why?

---

**Task 1**
You have a vet appointment later this week on Sunday at 3:00 PM.

- Mark the appointment in your calendar.
- Specify that it is a personal event.
- Add a reminder.

**Evaluation Questions:**
- On a scale from 1 to 5 (1 = *Very Difficult*, 5 = *Very Easy*), how would you rate completing this task on this prototype? Why?
- On a scale from 1 to 5 (1 = *Very Dissatisfied*, 5 = *Very Satisfied*), how would you rate completing this task on this prototype? Why?

---

**Task 2**
You must walk your dog later today.

- Add this task to your list.

**Evaluation Questions:**
- On a scale from 1 to 5 (1 = *Very Difficult*, 5 = *Very Easy*), how would you rate completing this task on this prototype? Why?
- On a scale from 1 to 5 (1 = *Very Dissatisfied*, 5 = *Very Satisfied*), how would you rate completing this task on this prototype? Why?

---

**Task 3**
You finished walking the dog.

- Mark the task as complete.

**Evaluation Questions:**
- On a scale from 1 to 5 (1 = *Very Difficult*, 5 = *Very Easy*), how would you rate completing this task on this prototype? Why?
- On a scale from 1 to 5 (1 = *Very Dissatisfied*, 5 = *Very Satisfied*), how would you rate completing this task on this prototype? Why?

---

**Task 4**
You have a lot of calendar events in Canvas for school, and it is inconvenient to switch between different calendar views.

- Your Canvas event file is located on your Desktop with the filename `events.ics`.
- Import all scheduled events from Canvas into Private Calendar.

**Evaluation Questions:**
- On a scale from 1 to 5 (1 = *Very Difficult*, 5 = *Very Easy*), how would you rate completing this task on this prototype? Why?
- On a scale from 1 to 5 (1 = *Very Dissatisfied*, 5 = *Very Satisfied*), how would you rate completing this task on this prototype? Why?

---

**Task 5**
The vet called and needs to reschedule your appointment to the next day at the same time.

- Edit the existing event to reflect this change.

**Evaluation Questions:**
- On a scale from 1 to 5 (1 = *Very Difficult*, 5 = *Very Easy*), how would you rate completing this task on this prototype? Why?
- On a scale from 1 to 5 (1 = *Very Dissatisfied*, 5 = *Very Satisfied*), how would you rate completing this task on this prototype? Why?

---

**Task 6**
The vet called again and needs to cancel your appointment until further notice.

- Update the calendar to reflect this cancellation.

**Evaluation Questions:**
- On a scale from 1 to 5 (1 = *Very Difficult*, 5 = *Very Easy*), how would you rate completing this task on this prototype? Why?
- On a scale from 1 to 5 (1 = *Very Dissatisfied*, 5 = *Very Satisfied*), how would you rate completing this task on this prototype? Why?

## Debrief

Thank you for completing the tasks. We would like to ask a few final questions to better understand your overall experience with the Private Calendar prototype.

- What tasks did you find easy to complete?
- What tasks did you find difficult to complete?
- On a scale from 1 to 5 (1 = *Very Unlikely*, 5 = *Highly Likely*), how likely would you be to use this calendar application over existing ones?
- Is there any additional feedback you would like to provide?

---

## Findings

Users were able to complete 92% of tasks.

All tasks were able to be complete except for two:

- "You must walk your dog later today, add this task to your list"

- "You finished walking the dog, mark the task as complete"



**Average Usability Score by Task:**


<img width="575" height="455" alt="f563e89b-06bd-4982-b4e4-2771f6954fd3" src="https://github.com/user-attachments/assets/4b33483a-667e-48dd-9850-81b0f95cfb56" />


**Distribution of Difficult Scores by Task:**

<img width="567" height="484" alt="b12908b7-20a0-4e23-bb52-bd0b7b696979" src="https://github.com/user-attachments/assets/fd3214a4-bff6-4c08-9c6b-5f82cfd28dc5" />

**Distribution of Satisfactory Scores by Task:**

<img width="567" height="484" alt="8ee06980-e70e-4c8f-aae5-63628e16ff50" src="https://github.com/user-attachments/assets/481c4dde-8be8-40c0-9f43-a53692d466a2" />


Our open-ended questions revealed one common theme which was lack of application feedback when creating an event which caused the users to be unaware if they successfully completed a task.

## Conclusions

Overall, participants could complete all seven tasks, indicating that the information architecture and basic interaction flows are reasonable for a formative prototype of a private calendar application. High difficulty and satisfaction scores for most tasks (especially Task 0, 2, 3, 5, and 6) suggest that core actions such as creating an account, managing to‑do items, and editing or canceling events are fundamentally understandable and efficient once discovered. However, lower scores and confusion on specific tasks show that the current design does not always communicate what is possible or when an action has succeeded, which negatively affects perceived usability.

Recommended design changes include adding clear visual confirmation when key actions are completed (for example, “Event created,” “Reminder added,” “Import complete,” or highlighting the new/updated event on the main calendar). Participants explicitly requested more “visual indicators,” and several moments of confusion (not seeing the edited event appear in the main view, not knowing whether a reminder was set, or whether the import finished) stemmed from missing feedback. Clarifying affordances, such as making the “Add Event” action discoverable from the calendar view itself, exposing a visible date selector, and surfacing reminder options more clearly, should improve both difficulty and satisfaction ratings for event‑related tasks.

Despite these issues, multiple aspects of the current design are worth preserving as‑is or with minimal adjustment. The fact that several participants rated most tasks highly (“5 – Very Easy” and “5 – Very Satisfied”) indicates that the general layout, mental model (events vs tasks), and import feature match user expectations once users understand where to act. The successful completion of tasks involving importing, marking tasks complete, and cancelling events also suggests that the underlying flows are sound, and are good candidates to refine visually rather than redesign structurally.

Finally, qualitative comments point to opportunities to enhance engagement and long‑term adoption through personalization and aesthetic polish. Requests for “more personable design options and features” imply that beyond basic usability, users may value customization (themes, view options, or personal categories) and a more inviting visual style for a private calendar that handles sensitive information. 

## Caveats

This study was a small‑scale formative usability test with only six participants, so the findings should be interpreted as directional insights rather than statistically generalizable results. Scores and observations may have depended heavily on this particular group’s familiarity with calendar tools and with the testing environment (using a laptop in an isolated study room), which may not represent the full target user population.​

Because the study did not use a think‑aloud protocol, the team relied primarily on post‑task ratings and debrief comments to infer user reasoning and pain points. Some underlying causes of confusion may remain unclear without concurrent verbal protocols or more detailed observational data. ​For example, whether participants misunderstood the concept of reminders versus simply not seeing the control was initially unclear until participants commented later.

The prototype itself also imposes constraints that may limit how issues are interpreted. Certain missing or unfinished features (such as limited reminder configuration or incomplete visual states) could exaggerate perceived difficulty relative to a deployment‑ready interface. In addition, the controlled test scenario may not fully reflect real‑world workflows where files or events come from diverse sources and contexts.

