Four polynomials $$poly_{instruction}^{Com_{prog}}(x)$$, $$poly_{R_l}^{Com_{prog}}(x)$$, $$poly_{R_r}^{Com_{prog}}(x)$$ and $$poly_{R_o}^{Com_{prog}}(x)$$ are constructed using Lagrange interpolation as following:

polynomial $$poly_{instruction}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,id_{add})=(3,1)$$, $$(g^2,id_{or})=(2,2)$$, $$(g^3,id_{and})=(6,1)$$ and $$(g^4,id_{xor})=(4,3)$$. Using Lagrange interpolation, have $$poly_{instruction}^{Com_{prog}}(x)=\sum_{i=1}^{4}y_iL_i(x)$$  where $$y_i=poly_{instruction}^{Com_{prog}}(x_i)=poly_{instruction}^{Com_{prog}}(g^i)$$ and $$L_i(x)=\prod_{j=0, j\neq i}^{4}\frac{x-x_j}{x_i-x_j}$$. Therefore, $$poly_{instruction}^{Com_{prog}}(x)=L_1(x)+2L_2(x)+L_3(x)+3L_4(x)$$ where $$L_1(x)=5x^3+3x^2+3x+5$$, $$L_2(x)=6x^3+6x^2+2x+2$$, $$L_3(x)=5x^3+4x^2+4x+6$$ and $$L_4(x)=5x^3+x^2+5x+2$$. Therefore, $$poly_{instruction}^{Com_{prog}}(x)=2x^3+x^2+5x$$


polynomial $$poly_{R_l}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,num_{R_{l_1}})=(3,2)$$, $$(g^2,num_{R_{l_2}})=(2,3)$$, $$(g^3,num_{R_{l_3}})=(6,1)$$ and $$(g^4,num_{R_{l_4}})=(4,2)$$. Therefore, $$poly_{R_l}^{Com_{prog}}(x)=2L_1(x)+3L_2(x)+L_3(x)+2L_4(x)=x^3+2x^2+5x+5$$. 


polynomial $$poly_{R_r}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,num_{R_{r_1}})=(3,3)$$, $$(g^2,num_{R_{r_2}})=(2,4)$$, $$(g^3,num_{R_{r_3}})=(6,5)$$ and $$(g^4,num_{R_{r_4}})=(4,5)$$. Therefore, $$poly_{R_r}^{Com_{prog}}(x)=3L_1(x)+4L_2(x)+5L_3(x)+5L_4(x)=5x^3+2x^2+6x$$. 

polynomial $$poly_{R_o}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,num_{R_{o_1}})=(3,1)$$, $$(g^2,num_{R_{o_2}})=(2,2)$$, $$(g^3,num_{R_{o_3}})=(6,3)$$ and $$(g^4,num_{R_{o_4}})=(4,4)$$.  Therefore, $$poly_{R_o}^{Com_{prog}}(x)=L_1(x)+2L_2(x)+3L_3(x)+4L_4(x)=3x^3+3x^2+4x$$.
