# 1. Mono CQRS (Replication Streaming, with WAL in Postgres)

* simple scale
* But, there is only 1 write database, and multiple read databases
* high consistency

Command and Query have been implemented in the same project. <br>
When read/write databases are the same, this pattern should fit. <br>
Example: The customer can register, read, edit their profile, and set preferences. <br>
This is a simple one database type is enough. <br>

![Mini Integration-CQRS - Evaluation](https://github.com/user-attachments/assets/2886f067-785a-4f55-973e-92f0eabb0b45)



# 2. Distributed CQRS (Eventually Consistency)

* Large and high scale
* All involved databases are available for read/write
* but eventually consistency

Command and Query have been implemented in the different projects. <br>
When read/write databases differ, this pattern should apply. <br>
Example: The customer can register, edit their profile, and set preferences, <br> 
But there is a large report that needs to be run, or <br>
customer required to do the background in AML service that requires a faster database such as MongoDB, <br>
A report related to the customer's relationship that needs GraphDB

![Mini Integration-CQRS - Evaluation2](https://github.com/user-attachments/assets/b4d45d3d-93e8-4424-9dbf-9076029d7384)
