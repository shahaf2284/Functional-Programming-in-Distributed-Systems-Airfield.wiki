Welcome to the Functional-Programming-in-Distributed-Systems-Airfield wiki!

**Instructions**
1. Open 2 terminals in the pyrlang folder.
2. Run `make example2` on one of the terminals, this will be your python node(graphics).
3. on the second terminal, which will be the erlang node(controller) , run :
* `erl -name controller@127.0.0.1 -setcookie COOKIE`
* `c(controller).`
* `controller:add_server(nodename[user@ip],xmin,xmax,ymin,ymax).`
* `controller:init().`
* `controller:start_simulation().`



