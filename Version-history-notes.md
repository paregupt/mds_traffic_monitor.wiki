# v0.06
* Added -intfcntrstr option, This option sends show interface counter detail command with ascii option.
* Use normally.
* If hitting CSCvt10895, try -intfstr 
* If hitting CSCvt10895 and running lower than 8.4(2), use -intfstr -intfcntrstr 
* -intfcntrstr with 8.4(2) and later will not work because the command output was changed.

# v0.05
* Port down reason and 8.4(2) coverage for b2b to 0
* Same working as 0.04

# v0.04
* Added -intfstr option
* Two-step polling
* 1st step: show modules and port-channel usage to build string for show interface
* 2nd step: Use the generated string to poll show interface and show interface transceiver detail. Show interface counter detail still gave problem.

# v0.03
* Same as 0.01 with enhanced parsing to handle dirty data 

# v0.01
* Initial version
* Uses multi-threaded commands using cli and json-rpc
* Does not work on 8.4(2)
