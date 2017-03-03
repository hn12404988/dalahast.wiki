## self
### self

This table contain some server information. Simply store them in a **key** to **value** way.

| key        | value         |
| ---------- |:-------------:|
| CHAR (100) | CHAR (100)    |

## info
### node

This table contain node information in this server.

| node       | interface    | private    | anti          | freeze     | check         |
| ---------- |:------------:| ---------- |:-------------:| ---------- |:-------------:|
| CHAR (300) | CHAR (10)    | INT        | INT           | INT        | INT           |

## error_log
### dalahast

This table contain error message when using dalahast class.

| node       | message      | message2   | time          | 
| ---------- |:------------:| ---------- |:-------------:|
| CHAR (100) | TEXT         | TEXT       | DATETIME      |

### error

This table is for user to use. Use dalahast class to log message.

| node       | message      | time       |
| ---------- |:------------:| ---------- |
| CHAR (100) | TEXT         | DATETIME   |  

### error_node_recv

This table contain the messages that `error_node` fail on parsing.

| message    | time         |
| ---------- |:------------:| 
| TEXT       | DATETIME     |
