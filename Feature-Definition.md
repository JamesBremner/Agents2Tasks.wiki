# Agents

An agent is specified by an input line of space delimited text beginning with 'a'

An agent has a specified name

An agent has a specified cost

An agent has a specified family

An agent has specified list of tasks it can be assigned to

# Group

A group is specified by an input line of space delimited text beginning with 'g'

A group has one specified group task that it can do

A group has a specified list of agents that are assigned together

# TimeSlots

A timeslot is specified by by an input line of space delimited text beginning with 't'

A timeslot has a specified time

A timeslot has a specified list of tasks and group tasks that need agents and group agents to be assigned to.  

# Tasks

Tasks are specified by being included in the list of task an agent can be assigned to AND in the list of tasks a timeslot needs agents for

# Group tasks

Group tasks are specified as the task a group can do AND in the list of tasks a timeslot needs agents for

# Agent Assignment

An agent is assigned to a task when it qualifies by being: 
 - able to do the task &
 - not been blocked by another assignment in the previous day or earlier in the same day &
 - the first qualified member of the same family as an agent already assigned to a task in the timeslot, or no family members of agents assigned tasks qualify &
 - having a lower previous workload than any other qualified agent &
 - the first specified qualified agent.

# Group assignment

A group is assigned to a group task when it qualifies by being:
- able to do the task &
- with no member blocked by another assignment in the previous day or earlier in the same day &
- having a lower previous workload than any other qualified group &
- the first specified qualified group.

