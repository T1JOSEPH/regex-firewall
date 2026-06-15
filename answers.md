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

## Task 3

Command:
grep -E -c ' 11.' firewall.log

Result:
33217

Explanation:
The expression 11. matches source IP addresses that begin with 11. The dot is escaped with . so it is treated as a literal dot instead of matching any character.

## Task 4

Command:
grep -E -c '[0-9]{7}$' firewall.log

Result:
2343

Explanation:
The expression [0-9]{7} matches exactly seven digits and the $ anchor forces the match to occur at the end of the line. This identifies events whose size field contains seven digits.

## Task 5

Command:
sed -E 's/^([0-9-]+) ([0-9:]+) ([A-Z]+) ([A-Z]+).*/\1 \3 \4/' firewall.log | grep -E '^[0-9]' | head -5

Result:
2018-05-25 FORWARD TCP
2018-02-22 FORWARD UDP
2018-03-20 REJECT UDP
2018-11-08 REJECT TCP
2018-07-24 REJECT TCP

Explanation:
The command uses capture groups to extract the date, action and protocol fields. The substitution rebuilds the line with backreferences \1, \3 and \4, and head -5 shows only the first five results.

## Task 6

Command:
grep -E -c ' ACCEPT TCP .* 80 [0-9]+$' firewall.log

Result:
93

Explanation:
The regex matches events where the action field is ACCEPT, the protocol field is TCP, and the destination port is 80. The end anchor ensures that port 80 is matched in the destination-port position before the size field.

## Task 7

Command:
grep -E -c '^[0-9]{4}-[0-9]{2}-[0-9]{2} 0[0-2]:' firewall.log

Result:
13138

Explanation:
The regex anchors the date at the start of the line and matches only hours 00, 01 and 02 using the character-class range [0-2]. This counts events that occurred between 00:00:00 and 02:59:59.
