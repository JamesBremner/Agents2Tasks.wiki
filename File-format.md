The files are space delimited text files.

# Input

## Agent

| Field | Value | Description
|---|---|---|
0 | 'a' | identifies a line specifying an agent
1 | string, no spaces | agent name
2 | double | cost of assigning agent to a task
3 | space delimited list of strings | task types agent can be assigned to

## Timeslot

| Field | Value | Description
|---|---|---|
0 | 't' | identifies a line specifying a timeslot
1 | string, no spaces | timeslot name
2 | space delimited list of strings | task types required for timeslot

## Example

```
a John 3 teacher cleaner 
a Margaret 4 accountant cleaner 
a Andrew 5 accountant teacher 
t 28/OCT/2023 8:30 teacher teacher cleaner 
t 29/OCT/2023/10:00 teacher accountant 
t 2/NOV/2023/8:30 teacher teacher accountant 
t 3/NOV/2023/10:00 teacher accountant 
```
