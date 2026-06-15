## Task 1

Command:
grep -E -c '^[0-9]' firewall.log

Result:
100000

Explanation:
The ^ anchor matches the beginning of the line and [0-9] matches any digit. Since event lines start with a date and header lines start with #, only firewall events are counted.