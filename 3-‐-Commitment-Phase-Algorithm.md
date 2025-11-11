Each line $$i$$ of program is as

$$opcode_i\hspace{3mm}R_{l_i}, \hspace{2mm}R_{r_i},\hspace{2mm}R_{o_i}$$

where $$i=1,2,..,s$$.

Corresponding to program, four polynomials $$poly_{op}(x)$$, $$poly_{R_l}(x)$$, $$poly_{R_r}(x)$$ and $$poly_{R_o}(x)$$ are constructed using Lagrange interpolation.

polynomial $$poly_{op}(x)$$ is constructed such that passes through points $$(g^i,id_{opcode_i})$$, $$i=1,2,...,s$$.

polynomial $$poly_{R_l}(x)$$ is constructed such that passes through points $$(g^i,num_{R_{l_i}})$$, $$i=1,2,...,s$$ where $$num_{R_{l_i}}$$ is the number of register in left input.

polynomial $$poly_{R_r}(x)$$ is constructed such that passes through points $$(g^i,num_{R_{r_i}})$$, $$i=1,2,...,s$$ where $$num_{R_{r_i}}$$ is the number of register in right input.
 
polynomial $$poly_{R_o}(x)$$ is constructed such that passes through points $$(g^i,num_{R_{o_i}})$$, $$i=1,2,...,s$$ where $$num_{R_{o_i}}$$ is the number of register in output.
