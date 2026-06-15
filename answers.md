## Task 1

Command:
grep -E -c '^[0-9]' firewall.log

Result:
100000

Explanation:
The ^ anchor matches the beginning of the line and [0-9] matches any digit. Since event lines start with a date and header lines start with #, only firewall events are counted.

## Task 2

Command:
grep -E -c ' (DROP|REJECT) ' firewall.log

Result:
60156

Explanation:
The group (DROP|REJECT) uses alternation to match either DROP or REJECT. Spaces are included around the group so the regex matches the action field only and not those letters appearing elsewhere in the line.