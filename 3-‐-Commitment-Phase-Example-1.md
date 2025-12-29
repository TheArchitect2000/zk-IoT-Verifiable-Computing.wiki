Com($$\mathbb{F_7}$$, $$pk$$, program): This function outputs $$(Com_0,Com_1)$$ that is calculated in the following steps:

Assume the following example:


$$and\hspace{3mm}R_1,\hspace{1mm}R_2,\hspace{1mm}R_3$$
$$or\hspace{3mm}R_2,\hspace{1mm}R_3,\hspace{1mm}R_4$$
$$and\hspace{3mm}R_3,\hspace{1mm}R_1,\hspace{1mm}R_5$$
$$xor\hspace{3mm}R_4,\hspace{1mm}R_2,\hspace{1mm}R_5$$

Four polynomials $$poly_{instruction}^{Com_{prog}}(x)$$, $$poly_{R_l}^{Com_{prog}}(x)$$, $$poly_{R_r}^{Com_{prog}}(x)$$ and $$poly_{R_o}^{Com_{prog}}(x)$$ are constructed using Lagrange interpolation as following:

polynomial $$poly_{instruction}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,id_{and})=(3,1)$$, $$(g^2,id_{or})=(2,2)$$, $$(g^3,id_{and})=(6,1)$$ and $$(g^4,id_{xor})=(4,3)$$. Using Lagrange interpolation, have $$poly_{instruction}^{Com_{prog}}(x)=\sum_{i=1}^{4}y_iL_i(x)$$ where $$y_i=poly_{instruction}^{Com_{prog}}(x_i)=poly_{instruction}^{Com_{prog}}(g^i)$$ and $$L_i(x)=\prod_{j=1, j\neq i}^{4}\frac{x-x_j}{x_i-x_j}$$. Now, Since $$L_1(x)=5x^3+3x^2+3x+5$$, $$L_2(x)=6x^3+6x^2+2x+2$$, $$L_3(x)=5x^3+4x^2+4x+6$$ and $$L_4(x)=5x^3+x^2+5x+2$$, therefore $$poly_{instruction}^{Com_{prog}}(x)=2x^3+x^2+5x$$.


polynomial $$poly_{R_l}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,num_{R_{l_1}})=(3,2)$$, $$(g^2,num_{R_{l_2}})=(2,3)$$, $$(g^3,num_{R_{l_3}})=(6,1)$$ and $$(g^4,num_{R_{l_4}})=(4,2)$$. $$poly_{R_l}^{Com_{prog}}(x)=\sum_{i=1}^{4}y_iL_i(x)=x^3+2x^2+5x+5$$. 


polynomial $$poly_{R_r}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,num_{R_{r_1}})=(3,3)$$, $$(g^2,num_{R_{r_2}})=(2,4)$$, $$(g^3,num_{R_{r_3}})=(6,5)$$ and $$(g^4,num_{R_{r_4}})=(4,5)$$. $$poly_{R_r}^{Com_{prog}}(x)=\sum_{i=1}^{4}y_iL_i(x)=5x^3+2x^2+6x$$. 


polynomial $$poly_{R_o}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,num_{R_{o_1}})=(3,1)$$, $$(g^2,num_{R_{o_2}})=(2,2)$$, $$(g^3,num_{R_{o_3}})=(6,3)$$ and $$(g^4,num_{R_{o_4}})=(4,4)$$. $$poly_{R_o}^{Com_{prog}}(x)=\sum_{i=1}^{4}y_iL_i(x)=3x^3+3x^2+4x$$. 

Using a polynomial commitment schema, commit to these four polynomial. Here, use KZG commitment schema. Therefore,

$$Com_{poly_{instruction}^{Com_{prog}}}^{kzg}=2pk(3)+pk(2)+5pk(1)=2(3)+5+5(6)=41\equiv 6(\textrm{mod}7)$$, 

$$Com_{poly_{R_l}^{Com_{prog}}}^{kzg}=pk(3)+2pk(2)+5pk(1)+5pk(0)=3+2(5)+5(6)+5(3)=58\equiv 2(\textrm{mod}7)$$,  

$$Com_{poly_{R_r}^{Com_{prog}}}^{kzg}=5pk(3)+2pk(2)+6pk(1)=5(3)+2(5)+6(6)=61\equiv 5(\textrm{mod}7)$$ and 

$$Com_{poly_{R_o}^{Com_{prog}}}^{kzg}=3pk(3)+3pk(2)+4pk(1)=48\equiv 6(\textrm{mod}7)$$.

Outputs of this phase are two commitments $$Com_0=Com_{poly_{R_l}^{Com_{prog}}}^{kzg}+Com_{poly_{R_r}^{Com_{prog}}}^{kzg}+Com_{poly_{R_o}^{Com_{prog}}}^{kzg}=13\equiv 6(\textrm{mod}7)$$ and $$Com_1=Com_{poly_{instruction}^{Com_{prog}}}^{kzg}=6$$.