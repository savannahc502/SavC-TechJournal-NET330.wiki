# Introduction
In the [previous lab](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-PT-Lab), I setup [OSPF](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-Notes) in packet tracer. Now, I want to add onto that lab and setup OSPF Authentication. 

# OSPF Authentication Configurations

Border Router: 
```
enable 
config t 
interface GigabitEthernet 0/0 
ip ospf message-digest-key 1 md5 testing 
ip ospf authentication message-digest
```

East Router: 
```
enable 
config t 
interface GigabitEthernet 0/0 
ip ospf message-digest-key 1 md5 testing 
ip ospf authentication message-digest
```

Data Center:
```
enable 
config t 
interface GigabitEthernet 0/0 
ip ospf message-digest-key 1 md5 testing 
ip ospf authentication message-digest 
exit
interface GigabitEthernet 0/1 
ip ospf message-digest-key 1 md5 testing 
ip ospf authentication message-digest 
exit
interface GigabitEthernet 0/2 
ip ospf message-digest-key 1 md5 testing 
ip ospf authentication message-digest
```

West Router:
```
enable 
config t 
interface GigabitEthernet 0/0 
ip ospf message-digest-key 1 md5 testing 
ip ospf authentication message-digest
```

# Example Completed Network Diagram

![image](https://github.com/user-attachments/assets/12042bd1-87fd-4d80-bb01-368a9d93563f)
