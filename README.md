# os-open-ended-lab

What the report covers

Task	Topic
1	Project_Hub workspace: mkdir, files, cp, mv, rename, find, wc
2	grep, head, tail, empty and largest files, directory structure
3	Users, groups, chmod (750, 600, 644, 400, 755), chown, chgrp
4	FCFS and non-preemptive SJF: Sets A, B and C with Gantt charts
5	lsblk, blkid, df, findmnt, mount options, loop-file practice disk
6	ps, renice, kill, pgrep, nice values
7	Answers to all 30 concept-check questions
Section 9	Self-assessment table (to be filled in by the student)

Running the scheduling script

Requires Python 3 only. No extra packages.

python3 sched.py A        # Practice Set A
python3 sched.py B        # Practice Set B
python3 sched.py C        # Practice Set C (own workload)
python3 sched.py A out.json   # also save results as JSON

Each run prints the execution order, Gantt chart, start, completion, turnaround and waiting time of every process, the averages for both algorithms, and the difference in average waiting time.

To test your own workload, edit the SETS dictionary at the top of sched.py. Each process is (name, arrival, burst).

Environment used

* Ubuntu 24.04 virtual machine, bash, GNU coreutils
* Commands ran as the ordinary user student. Administrator steps (groupadd, usermod, chgrp, loop device) ran from a root shell, equivalent to sudo.
* tree was not installed, so ls -R and find were used instead.
* The VM disks have no UUID or label, so Task 5 uses a 50 MB loop-file disk, removed at the end.

Notes

* PIDs, dates and sizes in the screenshots will differ on another machine. The commands and method are the same.
* Safe to repeat: everything was created inside the home directory of a test user, and the loop disk was unmounted and deleted.

Key results (Practice Set A)

Algorithm	Average WT	Average TAT
FCFS	6.83	10.67
SJF	4.33	8.17

SJF is better: the difference in average waiting time is 2.50.
