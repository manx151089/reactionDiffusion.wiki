Welcome to the reactionDiffusion wiki!

1. Create an add node with a single point at 0 0 0

2. Create a point group static enable base group

3. Create a point group move disable base group

4. Solver substeps set to 32

5. Create volume node with rank set to Vector and Name set to vel. In ints dimensions tab set size to 6 6 6. Uniform Samplint By size and Div size 0.1.

6.Connect to volume vop. Inside volume vop create a curl noise from P and multiply it down with your step size value ie. 0.01 then connect the output of your multiply to bind export vel. Connect the volume vop to input 2 of the solver.

7. create a blast and blast the group called move. Render it and Enjoy!