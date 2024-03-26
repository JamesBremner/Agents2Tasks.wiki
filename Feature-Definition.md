# Agents

An agent is specified by an input line of space delimited text beginning with 'a'

An agent has a specified name

An agent has a specified cost

An agent has a specified family

An agent has a specified list of tasks it can be assigned to

| Field | Value | Description
|---|---|---|
0 | 'a' | identifies a line specifying an agent
1 | string, no spaces | agent name
2 | double | cost of assigning agent to a task 
3 | string, no spaces | agent's family
4 | space delimited list of strings | task types agent can be assigned to

# Group

A group is specified by an input line of space delimited text beginning with 'g'.

A group has a name.

A group has one specified group task that it can do.

A group has a specified list of agents that are assigned together.  The agents specified as group members must be previously specified.  

| Field | Value | Description
|---|---|---|
0 | 'g' | identifies a line specifying a group
1 | string, no spaces | group name
2 | string, no spaces | task name
3 | space delimited list of strings | agents that belong to the group

# TimeSlots

A timeslot is specified by by an input line of space delimited text beginning with 't'

A timeslot has a specified time

A timeslot has a specified list of tasks and group tasks that need agents and group agents to be assigned to.  

| Field | Value | Description
|---|---|---|
0 | 't' | identifies a line specifying a timeslot
1 | string, no spaces | timeslot name
2 | space delimited list of strings | task types required for timeslot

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

| Field | Value | Description
|---|---|---|
0 | 'A' | assignment
1 | string | timeslot name
2 | string | agent name
3 | ' to ' | constant for readability
4 | string | task type

# Group assignment

A group is assigned to a group task when it qualifies by being:
- able to do the task &
- with no member blocked by another assignment in the previous day or earlier in the same day &
- having a lower previous workload than any other qualified group &
- the first specified qualified group.

| Field | Value | Description
|---|---|---|
0 | 'A' | assignment
1 | string | timeslot name
2 | string | agent name
3 | ' in ' | constant for readability
4 | string | group agent name<br> ( i.e. lead agent name + "_group" )
5 | ' to ' | constant for readability
6 | string | task type

