Proof($$\mathbb{F}$$, program, $$X$$)

Assume, initial values of registers are $$R_1^{(1)}=3$$, $$R_2^{(1)}=2$$, $$R_3^{(1)}=2$$, $$R_4^{(1)}=3$$ and $$R_5^{(1)}=5$$. Therefore, $$X=(3,2,2,3,5)$$.

1- The Prover executes program and commits to execution as following:

1-1 The Prover constructs $$6$$ polynomials $$poly_{R_{l_1}}^{prover}(x)$$, $$poly_{R_{l_2}}^{prover}(x)$$, $$poly_{R_{r_1}}^{prover}(x)$$, $$poly_{R_{r_2}}^{prover}(x)$$, $$poly_{R_{o_1}}^{prover}(x)$$, $$poly_{R_{o_2}}^{prover}(x)$$ using Lagrange interpolation. Note that each input and output are $$4$$-bits and each of their chunks ($$R_{l_j}$$, $$R_{r_j}$$ and $$R_{o_j}$$, $$j=1,2$$) are $$2$$-bits. These polynomials are constructed on chunks.   


The polynomial $$poly_{R_{l_1}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{l_{11}}})=(3,2)$$, $$(g^2, v_{R_{l_{21}}})=(2,2)$$, $$(g^3, v_{R_{l_{31}}})=(6,2)$$, $$(g^4, v_{R_{l_{41}}})=(4,3)$$, where $$v_{R_{l_{i1}}}$$ is value of the first chunk of the left input in line $$i$$. Therefore, $$poly_{R_{l_1}}^{prover}(x)=2L_1(x)+2L_2(x)+2L_3(x)+3L_4(x)=5x^3+x^2+5x+4$$.

The polynomial $$poly_{R_{l_2}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{l_{12}}})=(3,0)$$, $$(g^2, v_{R_{l_{22}}})=(2,0)$$, $$(g^3, v_{R_{l_{32}}})=(6,0)$$, $$(g^4, v_{R_{l_{42}}})=(4,0)$$, where $$v_{R_{l_{i2}}}$$ is value of the second chunk of the left input in line $$i$$. Therefore, $$poly_{R_{l_2}}^{prover}(x)=0L_1(x)+0L_2(x)+0L_3(x)+0L_4(x)=0$$.


 The polynomial $$poly_{R_{r_1}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{r_{11}}})=(3,2)$$, $$(g^2, v_{R_{r_{21}}})=(2,3)$$, $$(g^3, v_{R_{r_{31}}})=(6,1)$$, $$(g^4, v_{R_{r_{41}}})=(4,1)$$,, where $$v_{R_{r_{i1}}}$$ is value of the first chunk of the right input in line $$i$$. Therefore, $$poly_{R_{r_1}}^{prover}(x)=2L_1(x)+3L_2(x)+L_3(x)+L_4(x)=3x^3+x^2+3$$. 

 The polynomial $$poly_{R_{r_2}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{r_{12}}})=(3,0)$$, $$(g^2, v_{R_{r_{22}}})=(2,0)$$, $$(g^3, v_{R_{r_{32}}})=(6,1)$$, $$(g^4, v_{R_{r_{42}}})=(4,1)$$, where $$v_{R_{r_{i2}}}$$ is value of the second chunk of the right input in line $$i$$. Therefore, $$poly_{R_{r_2}}^{prover}(x)=0L_1(x)+0L_2(x)+L_3(x)+L_4(x)=3x^3+5x^2+2x+1$$.
 
  The polynomial $$poly_{R_{o_1}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{o_{11}}})=(3,2)$$, $$(g^2, v_{R_{r_{21}}})=(2,3)$$, $$(g^3, v_{R_{r_{31}}})=(6,0)$$, $$(g^4, v_{R_{r_{41}}})=(4,2)$$,  where $$v_{R_{o_{i1}}}$$ is value of the first chunk of the output in line $$i$$. Therefore, $$poly_{R_{o_1}}^{prover}(x)=2L_1(x)+3L_2(x)+2L_4(x)=3x^3+5x^2+x+6$$. 

The polynomial $$poly_{R_{o_2}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{o_{12}}})=(3,0)$$, $$(g^2, v_{R_{r_{22}}})=(2,0)$$, $$(g^3, v_{R_{r_{32}}})=(6,0)$$, $$(g^4, v_{R_{r_{42}}})=(4,1)$$,  where $$v_{R_{o_{i2}}}$$ is value of the second chunk of the output in line $$i$$. Therefore, $$poly_{R_{o_2}}^{prover}(x)=L_4(x)=5x^3+x^2+5x+2$$. 