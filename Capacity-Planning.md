Basic Model of System Capacity

There are three variables that form the basic model of system capacity. These variables are

    Observation time (T), the amount of time that the server is monitored for activity

    Busy time (B), the amount of time that the server was active during the observation time

    Completions (C), the number of transactions completed during the observation period

Data	Description	Formula
CPU Utilization	The percentage of CPU capacity used during a specific period of time.	U = B/T
Transaction throughout of the system	The average number of transactions completed during a specified period of time.	X = C/T
Average service time	The average time to complete a transaction.	S = B/C
Transaction capacity of the system	The number of transactions the server handles.	Cp = 1/S
Average queue length	The average number of transactions in queue.	Q = U/(1-U)
Average response time	The average time to respond to a transaction.	R = Q*S
