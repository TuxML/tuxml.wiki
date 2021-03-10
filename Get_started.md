<sub>Last update : 2020-2021</sub>

# Fast run

1. `git clone https://github.com/TuxML/tuxml.git`
2. `python3 kernel_generator.py` **/!\ ERROR tuxml/tartuxml-gcc6:prod not found**

## Example of others commands

All the possible arguments are documented in the [User's documentation](User_documentation) section.

- A simple compilation: **ERROR**
  `python3 kernel_generator.py` 
- With unit testing: **TO CHECK**
  `python3 kernel_generator.py --unit-testing` 
- With a custom .config file: **TO CHECK**
  `python3 kernel_generator.py --config /.config` 
- With gcc version 8 : **TO CHECK**
  `python3 kernel_generator.py --compiler gcc8` 
- Running 100 compilations on 2 cpu cores: **TO CHECK**
  `python3 kernel_generator.py 100 -n 2` or 
  `python3 kernel_generator.py 100 --number_cpu 2` 
- Running 4 compilations on 16 cpu cores with kernel version 4.15.1: **TO CHECK**
   `python3 kernel_generator.py 4 -n 16 --linux_version 4.15.1` 

### What's next

Consult the [User's documentation](User_documentation)