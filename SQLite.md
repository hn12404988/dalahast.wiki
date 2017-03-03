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

### request

This table contain error message from a hast request.

| from_node  | to_server    | to_node    | message       | reply      | time          |
| ---------- |:------------:| ---------- |:-------------:| ---------- |:-------------:|
| CHAR (100) | INT          | CHAR (100) | TEXT          | TEXT       | DATETIME      |

### socket

This table contain error message from client's failing.

| from_node  | to_server    | to_node    | message       | error_flag | time          |
| ---------- |:------------:| ---------- |:-------------:| ---------- |:-------------:|
| CHAR (100) | INT          | CHAR (100) | TEXT          | INT        | DATETIME      |

## topology

### topology

This table contain topology information in this server.

| from_node  | to_server    | to_node    | type          |
| ---------- |:------------:| ---------- |:-------------:|
| CHAR (100) | CHAR (50)    | CHAR (100) | CHAR (50)     |

## tcp

### port

This table contain port information of address list this server.

| server_id  | port         | name       |
| ---------- |:------------:| ---------- |
| INT        | INT          | CHAR (100) |

### server

This table contain ip information of address list this server.

| id         | ip           |
| ---------- |:------------:|
| INT        | CHAR (30)    |