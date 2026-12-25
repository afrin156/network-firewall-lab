# Test cases

| # | From | Action | Expected | Actual |
|---|---|---|---|---|
| 1 | HR PC1 | ping 192.168.10.12 | Success | |
| 2 | HR PC1 | ping 192.168.10.1 | Success | |
| 3 | HR PC1 | ping 192.168.20.11 | Blocked | |
| 4 | HR PC1 | ping 192.168.30.11 | Blocked | |
| 5 | HR PC1 | browse http://192.168.40.10 | Success | |
| 6 | HR PC1 | ping 192.168.40.10 | Blocked | |
| 7 | Finance PC1 | ping 192.168.10.11 | Blocked | |
| 8 | Finance PC1 | browse http://192.168.40.10 | Success | |
| 9 | Finance PC1 | ping 192.168.40.10 | Blocked | |
| 10 | IT PC1 | ping 192.168.10.11 | Success | |
| 11 | IT PC1 | ping 192.168.20.11 | Success | |
| 12 | IT PC1 | ping 192.168.40.10 | Success | |
| 13 | IT PC1 | browse http://192.168.40.10 | Success | |
