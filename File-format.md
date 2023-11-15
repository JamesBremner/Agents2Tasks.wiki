The files are space delimited text files.

## Optimization Specification

| Field | Value | Description
|---|---|---|
0 | 'o' | identifies a line specifying optimization method
1 | 'c' or 'f' | c optimizes for cost ( this is the default if this is missing )<br>f optimizes for keeping families together

## Agent Specification

| Field | Value | Description
|---|---|---|
0 | 'a' | identifies a line specifying an agent
1 | string, no spaces | agent name
2 | double | cost of assigning agent to a task ( ignored by family optimization )
3 | string, no spaces | agent's family ( ignored by cost optimization )
3 | space delimited list of strings | task types agent can be assigned to

## Timeslot Specification

| Field | Value | Description
|---|---|---|
0 | 't' | identifies a line specifying a timeslot
1 | string, no spaces | timeslot name
2 | space delimited list of strings | task types required for timeslot

## Assignments

On input, these lines are ignored if present

| Field | Value | Description
|---|---|---|
0 | 'F' or 'H' or 'A' | assignment by Maxflow or Hungarian or Agents2Tasks algorithm
1 | string | timeslot name
2 | string | agent name
3 | ' to ' | constant for readability
4 | string | task type

## Example

```
a John 3 teacher cleaner 
a Margaret 4 accountant cleaner 
a Andrew 5 accountant teacher 
t 28/OCT/2023 8:30 teacher teacher cleaner 
t 29/OCT/2023/10:00 teacher accountant 
t 2/NOV/2023/8:30 teacher teacher accountant 
t 3/NOV/2023/10:00 teacher accountant 
F 28/OCT/2023/8:30 John to teacher
F 28/OCT/2023/8:30 Andrew to teacher
F 28/OCT/2023/8:30 Margaret to cleaner
F 29/OCT/2023/10:00 John to teacher
F 29/OCT/2023/10:00 Andrew to accountant
F 2/NOV/2023/8:30 John to teacher
F 2/NOV/2023/8:30 Andrew to teacher
F 2/NOV/2023/8:30 Margaret to accountant
F 3/NOV/2023/10:00 John to teacher
F 3/NOV/2023/10:00 Andrew to accountant
H 28/OCT/2023/8:30 John to teacher
H 28/OCT/2023/8:30 Margaret to cleaner
H 28/OCT/2023/8:30 Andrew to teacher
H 29/OCT/2023/10:00 John to teacher
H 29/OCT/2023/10:00 Margaret to accountant
H 2/NOV/2023/8:30 John to teacher
H 2/NOV/2023/8:30 Margaret to accountant
H 2/NOV/2023/8:30 Andrew to teacher
H 3/NOV/2023/10:00 John to teacher
H 3/NOV/2023/10:00 Margaret to accountant
```
