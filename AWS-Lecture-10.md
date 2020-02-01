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

NOTE: Always consider every position as 2^x+1 (because say for 0th location 0,1 will form 2 cases)

Always start with `10.0.0.0` and add 16K i.e. 16384 i.e. 2^14 to it to get the final IP which turns out to be `10.0.63.255`

So, now since we have range from `10.0.0.0` to `10.0.63.255` and we want batches of 512 each, we can have the last 9 bits as 0 to 1 (i.e. everything in range i.e. 0 to 511 since 2^9 = 512) and increment the remaining beginning digits from 0 to 1 (while respecting `10.0.0.0` and `10.0.63.255`)

The initial and final IPs can be written as - (CIDR value can be written - 10.0.0.0/18 - note that the 18 is the initial bits and not the 16k i.e. last ones)
```
10.0.0.1
      10.       0.       0.       0
00000110.00000000.00000000.00000000

10.0.63.255
      10.       0.      63.     255 
00000110.00000000.00111111.11111111
```

Now, every the first 512 from 10.0.0.0 can be written as (CIDR value can be written - 10.0.0.0/23)
```
      10.       0.       0.       0
00000110.00000000.00000000.00000000

      10.       0.       1.     255
00000110.00000000.00000001.11111111
```

Now, the second 512 is from and can be written as (CIDR value can be written - 10.0.2.0/23)
```
      10.       0.       2.       0
00000110.00000000.00000000.00000000

      10.       0.       3.     255
00000110.00000000.00000011.11111111
```

The third 512 is from and can be written as (CIDR value can be written - 10.0.4.0/23)
```
      10.       0.       4.       0
00000110.00000000.00000000.00000000

      10.       0.       5.     255
00000110.00000000.00000011.11111111
```
