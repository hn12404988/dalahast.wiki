## Initiate dalahast

This page you will know **Admin Tool** in dalahast first, and run through a example about how to use this tools to initiate a dalahast server.

### Admin Tool

#### init.cpp

* This file is in the `admin` folder. You can compile this file with command:
```
g++ --std=c++11 -lsqlite3 -o init.o init.cpp
```
* Use this file to initiate a server. Just run `./init.o`, and following the instructions.

#### ip_and_port.cpp

* This file is in the `admin` folder. You can compile this file with command:
```
g++ --std=c++11 -lsqlite3 -o ip_and_port.o ip_and_port.cpp
```
* Use this file to modify `Address List` in this server. This file is executed with one of following parameters:
  * `--list-ip`    List all ip in the Address List.
  * `--add-ip`     Add a ip into Address List. 
  * `--clear-ip`   Remove one or all ip in Address List.
  * `--list-port`  List all port in the Address List.
  * `--add-port`   Add a port into Address List.
  * `--clear-port` Remove one or all port in Address List.
  * `--help`       Manual.
* If you are not familiar with `Address List`, please refer to the [Abstraction Layer](https://www.youtube.com/watch?v=kjUw3OXX_gw) video.

#### nodes.cpp

* This file is in the `admin` folder. You can compile this file with command:
```
g++ --std=c++11 -lsqlite3 -o nodes.o nodes.cpp
```
* Use this file with following parameters:
  * `--log`   *Optional* This parameter will log node information to sqlite database.
  * Use one of these paramters:
    * `--compile` Compile nodes with this command `g++ --std=c++11 -lsqlite3 name.o name.cpp`.
    * `--start`   Start the nodes.
    * `--stop`    Stop the nodes.
    * `--reset`   Stop, compile, and start the nodes again.
    * `--check`   Check the nodes running or not.
  * `name`  *Optional*  Specify nodes or all nodes in default.
  * `--help` Manual
* Some examples show how to use this file:
  * `./nodes.o --log --compile` Compile all nodes, and log them.
  * `./nodes.o --reset topology/init`  Stop, compile, and start `topology/init` node.


### Step by Step

Actually, it's pretty simple. There are only six steps, after you download dalahast.

* Compile **Admin Tool** files above. (If you use dalahast image running on container, you can skip this step.)
* `./init.o` and following the instructions.
* If you need to modify **Address List**, then `./ip_and_port.o --help`
* `./nodes.o --log --compile`.
* `./nodes.o --start`
* Start your web server locate root at `html` folder. If you have `python` installed, you can use:
```
python -m SimpleHTTPServer <your-port>
```
* Modify `error_log.html` and `topology.html` files in `html` folder. Let web socket connect to your web socket ip and port.
* Done. Open your browser, and go to `http://your-ip:your-port/main.html` to check whether dalahast running well or not. 