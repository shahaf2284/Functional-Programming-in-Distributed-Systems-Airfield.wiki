Welcome to the Functional-Programming-in-Distributed-Systems-Airfield wiki!

**Instructions**
**Prerequisites** - Pyrlang - install from [Here](https://github.com/Pyrlang/Pyrlang)

Pygame - install with `pip install pygame`

If ran on only one pc, can use `./open_terminals.sh`.

*Alert* - make sure `controller.erl` has the correct ips and nodes(lines 17-20)
Instructions for multiple computers-
1. Open 6 terminals in the pyrlang folder.
2. Run `epmd -daemon` on one of them, this will be the python node.
3. Run `make example2` on one of the terminals, this will be your python node(graphics).
4. on the second terminal, which will be the erlang node(controller) , run :
* `erl -name controller@NODEIP -setcookie COOKIE`
* `c(controller).`
* `c(tower).`
* `c(plane).`
Now open 4 more terminals, these will be the control towers a,b,c,d
* `erl -name a@127.0.0.1 -setcookie COOKIE`
* `erl -name b@127.0.0.1 -setcookie COOKIE`
* `erl -name c@127.0.0.1 -setcookie COOKIE`
* `erl -name d@127.0.0.1 -setcookie COOKIE`

Now we just want to run this command at the controller's terminal :
`controller:start_controller().`




