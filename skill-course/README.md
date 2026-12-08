# Skill Course for Moodle

**Skill Course** (`mod_skill`) is a Moodle activity module from Skill Nordic AS. It brings the learning tools from
Skill Nordic into Moodle courses. This page is the public documentation and issue tracker for the plugin. The plugin
itself is available in the Moodle Marketplace. This repository holds no code.

- [What Skill Course does](#what-skill-course-does)
- [Requirements](#requirements)
- [Installation and connection](#installation-and-connection)
- [When the subscription ends](#when-the-subscription-ends)
- [Data sent to Skill Nordic](#data-sent-to-skill-nordic)
- [Report a bug](#report-a-bug)
- [Support](#support)

## What Skill Course does

- **Conversation exercises** with a voice: students talk to a role character and get feedback.
- **Quizzes and learning games** made from the course content.
- **Study companion** that answers questions from the course.
- **Course builder:** turn your own material into a finished Moodle course, and update it later.
- **Skill blocks** for the text editor: text boxes, cards, lists, images, video and buttons.

The tools run on the Skill Nordic service. The plugin shows them inside Moodle. Grades, completion and feedback are
stored in Moodle. The activities also open in the Moodle app.

All tools are included in every plan. The plans differ only in how many AI credits you get each month. AI use in every
tool is drawn from one shared pool of credits per month.

The report and the student lists follow separate and visible groups and groupings. A teacher without *Access all
groups* sees only the students in their own groups.

## Requirements

- Moodle 4.5 to 5.3. Tested with PostgreSQL and MariaDB.
- **An account and a subscription with Skill Nordic** for the tools. You can buy a plan on the plugin's page in the
  Moodle Marketplace. Organisations that already have a Skill Nordic account can use the free option and connect the
  plugin with their key.
- The Moodle server must be able to reach `https://www.skillnordic.no` over HTTPS.

Without an account, the plugin installs and works, but only the free Skill blocks library and the gradebook repair
tool are available.

## Installation and connection

1. Install the plugin as usual (*Site administration → Plugins → Install plugins*), or put the folder `skill` in
   `mod/` and run the upgrade.
2. Press **Connect to Skill**. While the site is not connected, site administrators see a short message with this
   button at the top of the Moodle pages. Teachers and students never see it. The same button is on
   *Site administration → Plugins → Activity modules → Skill Course*. There you can also enter the server address
   (`https://www.skillnordic.no/moodle`) and the connection key from your organisation's page at Skill Nordic by hand.
3. The settings page shows whether the connection works and which tools your organisation has.
4. Teachers add the activity **Skill Course** to a course and choose a tool and its content.

Two settings are off by default: *Send plugin versions* (`mod_skill/sendversions`) and *Switch on the Vimeo player*
(`mod_skill/enablevimeo`). The plugin does not switch them on by itself. Sites where an earlier version switched the
Vimeo player on keep it.

## When the subscription ends

The tools keep working for **14 days after the end of the last paid period**. Then they are turned off. All content in
Moodle stays: activities, grades, completion and feedback.

## Data sent to Skill Nordic

The plugin only sends what the tool needs. All requests are signed with the site's connection key.

| When | What is sent |
|---|---|
| A student opens an activity | A pseudonymous user id (never the Moodle user id), the activity and its settings, the site address, the user's language and the colours of the course theme. The student's full name stays in the browser and is not sent to the server |
| Activities that read the course (for example the study companion), and quizzes made from the course | The text and files of the course. The teacher can leave items out |
| Personal activities | The teacher's choices for the student. Free text is checked for sensitive data before it is saved |
| Conversation exercises | The student's voice and messages during the exercise, to give feedback. They are deleted when the feedback is ready |
| A teacher opens the activity settings, the Skill blocks panel or the course builder, or creates content in Skill Nordic from Moodle | The teacher's e-mail address, to find the teacher's Skill Nordic user. For the course builder also the course id, name and short name |
| In the background | The organisation's id and the user's language, to fetch the organisation's tools and subscription status. For activities that read the course, a scheduled task sends changes in the course content |
| Only if an administrator turns on *Send plugin versions* | The site address and the installed versions of Skill Course, Skill Portal and Skill Theme. Nothing about users |

The privacy provider declares all of this (*Site administration → Users → Privacy and policies → Plugin privacy
registry*).

**Subprocessors:**

| Subprocessor | What for |
|---|---|
| Serve the World | Servers in Norway |
| Anthropic | AI |
| ElevenLabs | Voice in conversation exercises |
| Hetzner | Backup |

## Report a bug

[Open a new issue for Skill Course](https://github.com/Skillnordic/skill-theme-marketplace/issues/new?template=skill-course-bug.yml).
The form adds the label `skill-course`. If you open a blank issue, write «Skill Course» in the title. Include:

- your Moodle version (for example 4.5.3 or 5.1);
- the Skill Course version (*Site administration → Plugins → Plugins overview*);
- the browser and device;
- what you did, what you expected, and what happened;
- a screenshot, if it helps.

Please do not post passwords, connection keys or personal data about your users in an issue. Issues here are public.

To suggest an improvement, open an issue and describe what you would like Skill Course to do, and why.

## Support

Customers can also contact us at **support@skillnordic.no**. We answer within two working days.

## Licence

Skill Course is free software under the GNU GPL v3 or later. Copyright 2026 Skill Nordic AS.
