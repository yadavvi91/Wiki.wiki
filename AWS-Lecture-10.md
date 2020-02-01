CIDR https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing

Total 16K IPs with groups of 500

i.e. 16384 IPs with 512 IPs in each group.

```
32 bits for IPv4
00000000.00000000.00000000.00000000
which becomes -
00000000.00000000.00 0     0    0    0    0    0  .0   0   0  0  0  0 0 0
                     16384 8192 4096 2048 1024 512 256 128 64 32 16 8 4 2
```

(NOTE: Always consider every position as 2^x+1 (because say for 0th location 0,1 will form 2 cases)