Four polynomials $$poly_{instruction}^{Com_{prog}}(x)$$, $$poly_{R_l}^{Com_{prog}}(x)$$, $$poly_{R_r}^{Com_{prog}}(x)$$ and $$poly_{R_o}^{Com_{prog}}(x)$$ are constructed using Lagrange interpolation as following:

polynomial $$poly_{instruction}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,id_{add})=(3,1)$$, $$(g^2,id_{or})=(2,2)$$, $$(g^3,id_{and})=(6,1)$$ and $$(g^4,id_{xor})=(4,3)$$.


polynomial $$poly_{R_l}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,num_{R_{l_1}})=(3,2)$$, $$(g^2,num_{R_{l_2}})=(2,3)$$, $$(g^3,num_{R_{l_3}})=(6,1)$$ and $$(g^4,num_{R_{l_4}})=(4,2)$$.


polynomial $$poly_{R_r}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,num_{R_{r_1}})=(3,3)$$, $$(g^2,num_{R_{r_2}})=(2,4)$$, $$(g^3,num_{R_{r_3}})=(6,5)$$ and $$(g^4,num_{R_{r_4}})=(4,5)$$.

polynomial $$poly_{R_o}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,num_{R_{o_1}})=(3,1)$$, $$(g^2,num_{R_{o_2}})=(2,2)$$, $$(g^3,num_{R_{o_3}})=(6,3)$$ and $$(g^4,num_{R_{o_4}})=(4,4)$$.

