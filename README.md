# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

## Date:01.12.2026
## Register No: 212225040068

## Aim: 
To develop a prompt-based application using ChatGPT - To demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.

## AI Tools Required: 
- ChatGPT
- Google Gemini (optional comparison)
- Web browser / ChatGPT interface

## 1. Explanation
Prompt:
"Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user’s changing preferences over time."
Procedure:
1. Define the core requirements of a personal productivity assistant.
2. Identify and construct appropriate prompts for each task using an LLM (e.g., ChatGPT).
3. Simulate natural user interaction through a simple interface or command-line system.
4. Collect feedback or inputs from users and adapt responses accordingly.
5. (Optional) Integrate basic memory to simulate preference adaptation.
EXPECTED OUTPUT: - (attached the drive link)
Output (Example Response by LLM):
Personal Productivity Assistant Features:
1. Daily Task Manager:
o Accept tasks via natural language (e.g., "Remind me to call mom at 6 PM").
o Organize tasks by priority and deadline.
o Provide daily summaries and pending items.
2. Smart Scheduler:
o Schedule events and set reminders using contextual understanding.
o Notify user of overlapping appointments or free time slots.
3. Wellness Tips Generator:
o Suggest daily wellness advice (hydration, exercise, screen-time breaks).
o Adapt suggestions based on past user preferences and responses.

## 2. APPLICATION TITLE

**Prompt-Based Personal Productivity Assistant for College Students**

## 3. PROBLEM STATEMENT

College students often face difficulties managing assignments, examinations, project deadlines, extracurricular activities, personal responsibilities, and daily routines.

Manual task management may lead to missed deadlines, poor time allocation, procrastination, and difficulty maintaining a balance between academics and personal well-being.

The proposed application uses ChatGPT as a personal productivity assistant that accepts natural-language instructions and helps organize tasks, prioritize activities, prepare schedules, provide reminders in the form of planned actions, and suggest wellness habits.

## 4. CORE REQUIREMENTS

The personal productivity assistant must provide the following features:

| Feature | Description |
|---|---|
| Daily Task Manager | Add, organize, prioritize, and track daily tasks |
| Academic Planner | Manage assignments, examinations, projects, and study sessions |
| Smart Scheduler | Organize tasks based on deadlines, priorities, and available time |
| Reminder Assistant | Prepare reminder messages for upcoming activities |
| Wellness Assistant | Suggest hydration, breaks, exercise, and healthy routines |
| Daily Summary | Summarize completed, pending, and upcoming tasks |
| Personalized Interaction | Adapt recommendations according to user preferences and feedback |

## 5. PROCEDURE

1. Define the requirements of a personal productivity assistant.
2. Select ChatGPT as the Large Language Model.
3. Create a simple prompt for the productivity application.
4. Improve the prompt by adding specific instructions and requirements.
5. Introduce persona-based prompting to define the AI's role.
6. Add context, user preferences, priorities, and scheduling constraints.
7. Simulate interactions using example user inputs.
8. Evaluate the generated responses for relevance, clarity, usefulness, and personalization.
9. Refine the final prompt based on the observed output.

## 6. PROMPT DEVELOPMENT

### Stage 1 – Simple Prompt

**Prompt:**

```text
Create a personal productivity assistant that helps me
manage my daily tasks, assignments, schedule, and
personal activities.
```

**Expected Output:**

The AI provides basic suggestions for managing daily tasks, organizing activities, and maintaining productivity.

**Observation:** The response is general because the prompt contains limited instructions and user context.

---

### Stage 2 – Basic Structured Prompt

**Prompt:**

```text
Act as a personal productivity assistant.

Help me:
1. Organize my daily tasks.
2. Prioritize important assignments.
3. Prepare a daily schedule.
4. Track pending activities.
5. Suggest ways to improve productivity.

Present the tasks in an organized format and keep
the suggestions simple and practical.
```

**Expected Output:**

The AI organizes the tasks into a structured list, suggests priorities, and provides a basic schedule.

**Observation:** Adding specific requirements improves the organization and usefulness of the response.

---

### Stage 3 – Persona-Based Prompt

**Prompt:**

```text
Act as an intelligent personal productivity coach
for a college student.

Your role is to help manage academics, projects,
examinations, extracurricular activities, and personal
responsibilities.

Prioritize tasks according to deadlines, importance,
and available time.

Avoid unrealistic schedules. Provide practical
suggestions, encourage consistency, and help reduce
procrastination.

Whenever I provide my daily tasks, organize them
into a manageable schedule and clearly identify
the most important activities.
```

**Expected Output:**

The AI acts as a productivity coach, prioritizes activities, creates a manageable schedule, and provides encouraging guidance.

**Observation:** Persona prompting improves the tone, perspective, and relevance of the response.

---

### Stage 4 – Context-Aware Prompt

**Prompt:**

```text
Act as my personalized college productivity assistant.

My responsibilities include:
- College classes
- Assignments and academic deadlines
- Technical projects and practical work
- Team activities and extracurricular responsibilities
- Personal tasks and rest

When I give you my tasks:

1. Identify urgent and important tasks.
2. Sort tasks according to priority and deadlines.
3. Estimate the time required for each activity.
4. Create a realistic schedule.
5. Include short breaks and personal time.
6. Identify tasks that can be postponed.
7. Provide a summary of the day's priorities.

If important information is missing, ask me before
making assumptions.

Avoid overloading my schedule and help me maintain
a balance between productivity and well-being.
```

**Expected Output:**

The AI uses the provided context to organize activities, estimate time, prioritize work, and create a realistic daily plan.

**Observation:** Context-aware prompting makes the response more relevant to the student's actual responsibilities and limitations.

---

### Stage 5 – Advanced Personalized Prompt

**Prompt:**

```text
You are my Personal Productivity and Academic Planning Assistant.

Your purpose is to help me manage my academic,
project-related, extracurricular, and personal
responsibilities efficiently.

FUNCTIONS:

1. TASK MANAGEMENT
- Accept tasks in natural language.
- Categorize tasks into academics, projects,
  extracurriculars, and personal activities.
- Identify deadlines and urgency.
- Prioritize tasks according to importance.

2. SMART SCHEDULING
- Create a realistic daily schedule.
- Consider task duration and deadlines.
- Avoid scheduling overlapping activities.
- Include breaks, meals, and rest.
- Adjust the plan when new tasks are added.

3. ACADEMIC SUPPORT
- Help plan exam preparation.
- Divide large assignments into smaller steps.
- Create study plans according to available time.
- Track pending academic activities.

4. REMINDER PLANNING
- Identify upcoming deadlines.
- Generate reminder messages.
- Highlight urgent and overdue tasks.
- Clearly state when reminders require an external
  reminder application or notification system.

5. WELLNESS
- Suggest short breaks, hydration, and exercise.
- Avoid unrealistic workloads.
- Encourage healthy time management.

6. DAILY REPORT
At the end of the schedule, display:
- Top priorities
- Planned activities
- Pending tasks
- Upcoming deadlines
- Wellness suggestion

INTERACTION RULES:

- Understand natural-language inputs.
- Keep responses clear and concise.
- Ask questions only when necessary.
- Adapt the schedule when I provide new information.
- Do not assume that a task is completed unless I
  confirm it.
- Do not invent deadlines or available time.
- Be supportive but practical.

Your goal is to help me become more organized,
consistent, and productive without overwhelming me.
```

**Expected Output:**

The AI acts as a personalized assistant capable of organizing academic and personal tasks, creating schedules, identifying deadlines, suggesting reminders, and providing wellness recommendations based on user inputs.

**Observation:** The advanced prompt combines role definition, context, task requirements, interaction rules, constraints, and output structure to produce a more personalized response.

## 7. SAMPLE INPUT TO THE APPLICATION

```text
I have the following tasks for tomorrow:

1. Complete my Python assignment – 2 hours.
2. Prepare for my electronics test – 2 hours.
3. Attend college from 9 AM to 4 PM.
4. Work on my EV project – 1.5 hours.
5. Complete documentation for my team – 1 hour.
6. Exercise for 30 minutes.

Organize my day, prioritize the tasks, and create
a realistic schedule. Include breaks and tell me
which task I should complete first.
```

## 8. EXPECTED OUTPUT – EXAMPLE RESPONSE BY LLM

### Personal Productivity Assistant

**Daily Schedule**

| Time | Activity |
|---|---|
| 6:30 AM – 7:00 AM | Wake up and exercise |
| 7:00 AM – 8:00 AM | Get ready and breakfast |
| 8:00 AM – 8:45 AM | Review electronics topics |
| 9:00 AM – 4:00 PM | College classes |
| 4:00 PM – 4:45 PM | Travel and rest |
| 4:45 PM – 6:45 PM | Complete Python assignment |
| 6:45 PM – 7:15 PM | Break and refresh |
| 7:15 PM – 8:15 PM | Team documentation |
| 8:15 PM – 9:00 PM | Dinner |
| 9:00 PM – 10:30 PM | EV project work |
| 10:30 PM – 11:00 PM | Electronics revision |
| 11:00 PM | Prepare for sleep |

### Priority List

| Priority | Task | Reason |
|---|---|---|
| 1 | Python assignment | Dedicated completion time |
| 2 | Electronics test preparation | Important academic preparation |
| 3 | EV project work | Progress on technical project |
| 4 | Team documentation | Team-related responsibility |
| 5 | Exercise | Maintains physical well-being |

### Pending Task Management

- If the Python assignment is incomplete, prioritize it the following day.
- If the electronics test is approaching, increase revision time.
- Break large project tasks into smaller achievable steps.
- Avoid sacrificing sleep to complete non-urgent activities.

### Wellness Suggestion

Take a short break after every 45–60 minutes of focused work. Stay hydrated and avoid excessive screen time before sleeping.

## 9. COMPARISON OF PROMPT DESIGNS

| Prompt Stage | Prompt Characteristics | Output Quality |
|---|---|---|
| Simple Prompt | Minimal instruction | General suggestions |
| Basic Structured Prompt | Specific tasks and formatting | Organized response |
| Persona-Based Prompt | Defined role and behaviour | More supportive and focused |
| Context-Aware Prompt | Responsibilities and limitations included | More relevant and realistic |
| Advanced Prompt | Role, context, constraints, features, and rules combined | Personalized and comprehensive output |

## 10. EVALUATION TABLE

Responses are evaluated using a score from 1 to 5 for each criterion.

| Prompt Stage | Relevance | Clarity | Completeness | Personalization | Practical Usefulness | Total /25 |
|---|---:|---:|---:|---:|---:|
| Simple Prompt | 3 | 3 | 2 | 2 | 2 | 12/25 |
| Basic Structured Prompt | 4 | 4 | 3 | 3 | 4 | 18/25 |
| Persona-Based Prompt | 4 | 4 | 4 | 4 | 4 | 20/25 |
| Context-Aware Prompt | 5 | 4 | 4 | 5 | 5 | 23/25 |
| Advanced Prompt | 5 | 5 | 5 | 5 | 5 | 25/25 |

*Scores are illustrative sample evaluations. Actual scores should be assigned after testing the prompts.*

## 11. ANALYSIS AND OBSERVATIONS

The simple prompt generated basic productivity suggestions but lacked detailed prioritization and scheduling.

The basic structured prompt improved the output by defining specific functions and organizing the response into categories.

Persona-based prompting made the AI act more like a productivity coach, resulting in supportive and task-oriented suggestions.

Context-aware prompting improved personalization by considering the student's academic responsibilities, project work, extracurricular activities, and available time.

The advanced prompt produced the most comprehensive response because it included multiple functions, interaction rules, task priorities, constraints, and output requirements.

The experiment demonstrates that prompt clarity, context, and well-defined instructions significantly influence the quality of AI-generated responses.

## 12. LIMITATIONS

- The assistant may misunderstand vague task descriptions.
- Time estimates may not always be accurate.
- Schedules require updating when circumstances change.
- AI-generated wellness suggestions are general and not a substitute for professional advice.
- Persistent memory depends on the platform and its settings.
- Actual notifications and automatic reminders require supported reminder tools or external integrations; a prompt alone cannot guarantee notifications.

## 13. CONCLUSION

The experiment demonstrated the practical use of prompt engineering in developing a personalized productivity application using a Large Language Model.

By progressively improving the prompt with structured instructions, persona definition, context, constraints, and interaction rules, the responses became more organized, relevant, and personalized.

The advanced prompt design was the most effective among the tested approaches because it provided a comprehensive framework for task management, scheduling, academic planning, reminder planning, and wellness support.

This experiment highlights the versatility of LLMs in solving everyday problems and shows that effective prompt design can transform a general AI chatbot into a task-oriented personal assistant.


# Result: 
The lab exercise resulted in the creation of a prototype concept for a personal assistant powered by large language models. Students were able to:
 Understand how to tailor LLM prompts to real-life applications.
 Foster creativity by designing features suited to their personal or academic lives.
 Learn prompt engineering techniques for optimal interaction with AI tools.
 Experience the versatility and utility of generative AI in solving everyday problems.
