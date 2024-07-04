# Structure of Mongo object ID
![image](https://github.com/ehredev/web-cheatsheet/assets/54973552/6c60e4b8-1611-48e7-8b6b-1d45ee0a6ec2)

ex)5f2459ac9fa6dc2500314019  
5f2459ac: timestamp 1596217772 (Friday, 31 July 2020 17:49:32) to hexadecimal  
9fa6dc: Machine Identifier(can change by machine)
2500: Process ID(can change by machine/process)  
314019: An incremental counter
## Automation
```python
import datetime as dt

year, month, day, hour, minute, second = 2019, 1, 1, 0, 0, 0
q = int(input("1 : Full ID\n2 : Partial ID\n"))
if q == 1:
    full_id = input("Full ID: ")
    machine_id = full_id[8:14]
    process_id = full_id[14:18]
    counter = full_id[18:]
elif q == 2:
    machine_id = input("Machine ID: ")
    process_id = input("Process ID: ")
    counter = input("Counter: ")

print(format(int(str(dt.datetime(year, month, day, hour, minute, second).timestamp())[:8]), 'x')+machine_id+process_id+counter)```
