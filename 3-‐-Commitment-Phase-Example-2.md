Com($$\mathbb{F_7}$$,program): This function outputs $$(Com_0,Com_1)$$ that is calculated in the following steps:

Assume the following example:


$$add\hspace{3mm}R_1,\hspace{1mm}R_2,\hspace{1mm}R_3$$
$$or\hspace{3mm}R_2,\hspace{1mm}R_3,\hspace{1mm}R_4$$
$$sub\hspace{3mm}R_3,\hspace{1mm}R_5,\hspace{1mm}R_1$$
$$and\hspace{3mm}R_1,\hspace{1mm}R_2,\hspace{1mm}R_4$$

Four polynomials $$poly_{instruction}^{Com_{prog}}(x)$$, $$poly_{R_l}^{Com_{prog}}(x)$$, $$poly_{R_r}^{Com_{prog}}(x)$$ and $$poly_{R_o}^{Com_{prog}}(x)$$ are constructed using Lagrange interpolation as following:

polynomial $$poly_{instruction}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,id_{add})=(3,4)$$, $$(g^2,id_{or})=(9,2)$$, $$(g^3,id_{sub})=(10,5)$$ and $$(g^4,id_{and})=(13,4)$$. Using Lagrange interpolation, have $$poly_{instruction}^{Com_{prog}}(x)=\sum_{i=1}^{4}y_iL_i(x)$$ where $$y_i=poly_{instruction}^{Com_{prog}}(x_i)=poly_{instruction}^{Com_{prog}}(g^i)$$ and $$L_i(x)=\prod_{j=1, j\neq i}^{4}\frac{x-x_j}{x_i-x_j}$$. Now, Since $$L_1(x)=$$, $$L_2(x)=$$, $$L_3(x)=$$ and $$L_4(x)=$$, therefore $$poly_{instruction}^{Com_{prog}}(x)=$$.


polynomial $$poly_{R_l}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,num_{R_{l_1}})=(3,2)$$, $$(g^2,num_{R_{l_2}})=(9,3)$$, $$(g^3,num_{R_{l_3}})=(10,5)$$ and $$(g^4,num_{R_{l_4}})=(13,2)$$. $$poly_{R_l}^{Com_{prog}}(x)=\sum_{i=1}^{4}y_iL_i(x)=$$. 


polynomial $$poly_{R_r}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,num_{R_{r_1}})=(3,3)$$, $$(g^2,num_{R_{r_2}})=(9,4)$$, $$(g^3,num_{R_{r_3}})=(10,1)$$ and $$(g^4,num_{R_{r_4}})=(13,4)$$. $$poly_{R_r}^{Com_{prog}}(x)=\sum_{i=1}^{4}y_iL_i(x)=$$. 


polynomial $$poly_{R_o}^{Com_{prog}}(x)$$ is constructed such that passes through points $$(g,num_{R_{o_1}})=(3,1)$$, $$(g^2,num_{R_{o_2}})=(9,2)$$, $$(g^3,num_{R_{o_3}})=(10,3)$$ and $$(g^4,num_{R_{o_4}})=(13,1)$$. $$poly_{R_o}^{Com_{prog}}(x)=\sum_{i=1}^{4}y_iL_i(x)=$$. 

Using a polynomial commitment schema, commit to these four polynomial. Here, use KZG commitment schema. Therefore,

$$Com_{poly_{instruction}^{Com_{prog}}}^{kzg}=\equiv (\textrm{mod}17)$$, 

$$Com_{poly_{R_l}^{Com_{prog}}}^{kzg}=\equiv (\textrm{mod}17)$$,  

$$Com_{poly_{R_r}^{Com_{prog}}}^{kzg}=\equiv (\textrm{mod}17)$$ and 

$$Com_{poly_{R_o}^{Com_{prog}}}^{kzg}=\equiv (\textrm{mod}17)$$.

Outputs of this phase are two commitments $$Com_0=Com_{poly_{R_l}^{Com_{prog}}}^{kzg}+Com_{poly_{R_r}^{Com_{prog}}}^{kzg}+Com_{poly_{R_o}^{Com_{prog}}}^{kzg}=\equiv (\textrm{mod}17)$$ and $$Com_1=Com_{poly_{instruction}^{Com_{prog}}}^{kzg}=$$.