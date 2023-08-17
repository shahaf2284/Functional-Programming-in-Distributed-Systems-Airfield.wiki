Welcome to the Functional-Programming-in-Distributed-Systems-Airfield wiki!

**Instructions**


*Alert* - make sure `controller.erl` has the correct ips and nodes.
1. Open 6 terminals in the pyrlang folder.
2. Run `epmd -daemon` on one of them, this will be the python node.
3. Run `make example2` on one of the terminals, this will be your python node(graphics).
4. on the second terminal, which will be the erlang node(controller) , run :
* `erl -name controller@10.0.2.15 -setcookie COOKIE`
* `c(controller).`
* `c(tower).`
* `c(plane).`
Now open 4 more terminals, these will be the control towers a,b,c,d
* `erl -name a@10.0.2.15 -setcookie COOKIE`
* `erl -name b@10.0.2.15 -setcookie COOKIE`
* `erl -name c@10.0.2.15 -setcookie COOKIE`
* `erl -name d@10.0.2.15 -setcookie COOKIE`

Now we just want to run this command at the controller's terminal :
`controller:start_controller().`



