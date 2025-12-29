Com($$\mathbb{F_p}$$, $$pk$$, program): This function outputs $$(Com_0,Com_1)$$ that is calculated in the following steps:


Each line $$i$$ of program is as

$$instruction_i\hspace{3mm}R_{o_i}, \hspace{2mm}R_{l_i},\hspace{2mm}R_{r_i}$$

where $$i=1,2,..,s$$.

Corresponding to program, four polynomials $$poly_{instruction}^{Com_{prog}}(x)$$, $$poly_{R_l}^{Com_{prog}}(x)$$, $$poly_{R_r}^{Com_{prog}}(x)$$ and $$poly_{R_o}^{Com_{prog}}(x)$$ are constructed using Lagrange interpolation.

polynomial $$poly_{instruction}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g^i,id_{instruction_i})$$, $$i=1,2,...,s$$.

polynomial $$poly_{R_l}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g^i,num_{R_{l_i}})$$, $$i=1,2,...,s$$ where $$num_{R_{l_i}}$$ is the number of register in left input.

polynomial $$poly_{R_r}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g^i,num_{R_{r_i}})$$, $$i=1,2,...,s$$ where $$num_{R_{r_i}}$$ is the number of register in right input.
 
polynomial $$poly_{R_o}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g^i,num_{R_{o_i}})$$, $$i=1,2,...,s$$ where $$num_{R_{o_i}}$$ is the number of register in output.

Using a polynomial commitment schema,  commit to these four polynomials. Here, use KZG commitment schema. These commitments are shown by $$Com_{poly_{instruction}^{Com_{prog}}}^{kzg}$$, $$Com_{poly_{R_l}^{Com_{prog}}}^{kzg}$$,  $$Com_{poly_{R_r}^{Com_{prog}}}^{kzg}$$ and  $$Com_{poly_{R_o}^{Com_{prog}}}^{kzg}$$, where $$Com_{poly}^{kzg}=\sum_{i=0}^{deg_{poly}}poly_i\hspace{1mm}pk(i)$$ and $$poly_i$$ is coefficient of $$x^i$$ in polynomial $$poly(x)$$.

outputs of this phase are two commitments $$Com_0=Com_{poly_{R_l}^{Com_{prog}}}^{kzg}+Com_{poly_{R_r}^{Com_{prog}}}^{kzg}+Com_{poly_{R_o}^{Com_{prog}}}^{kzg}$$ and $$Com_1=Com_{poly_{instruction}}^{kzg}$$.