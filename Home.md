Welcome to the pleem wiki!

The objective for this webapp is to manage events and applications.

# E-R Model Diagram
![E-R Model Diagram](https://raw.githubusercontent.com/jirojo2/pleem/master/doc/diagrams/pleem-er.png)

# Requirements:
 - instance = event
 - members apply/register (profile, personal data, social? eestec.net profile?)
 - groups, made of members (set of members; owner should accept\invite them..), min/max size configurable
 - members \ groups can attach files \ attachments
 - status for members (predefined \ configured statuses)
 - admins, who can manage users & groups
 - admin can manage statuses, give them scores.
 - default unit is group. If a group is limited to 1 person, everything is inherited by user.
 - integration with eeste.net, especially for events!
 - easy skinning
 - cms with wysiwyg editor for static information pages

> they should apply, we should be able to accept them, they should be able to make teams (1+ members)  

> the admin should be able to change statuses, assign scores, and maybe do it without seeing the team/members  

> multiple admin roles  
> afaik there will be some judges => scores  


**TODO**: some UML / documentation