Welcome to the ddsip wiki!   
Now the GPL'd open source software ddsip (Dual Decomposition in Stochastic Integer Programming) implementig the decomposition by scenarios for two-stage mixed-integer stochastic problems is made available via github.    
This software uses (but does not contain) the IBM ILOG CPLEX Callable Library and Christoph Helmberg's Conic Bundle code.
When both are installed on your computer ddsip's Makefile has to be edited to contain the paths to them. A make should then be successful.   
A CPLEX installation and license are mandatory for compiling ddsip and solving the single-scenario MIPs.  
On the other hand Conic Bundle is not necessarily needed. In this case the macro CONIC_BUNDLE must not be defined in the Makefile. The decomposition algorithm in this case keeps the Lagrangean multipliers at zero and thus omits the nonanticipativity constraint. The outer Branch&Bound on the first-stage variables in that case is the only way to re-establish this condition.

The problem solved by the software, the description of the algorithm and of the inputs to the software are contained in ddsip-man.pdf being part of this git.