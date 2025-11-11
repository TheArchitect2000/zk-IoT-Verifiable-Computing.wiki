1- The Prover executes program and commits to execution as following:

1-1 The Prover constructs $$3c$$ polynomials $$poly_{R_{l_1}}(x)$$,..., $$poly_{R_{l_c}}(x)$$, $$poly_{R_{r_1}}(x)$$,..., $$poly_{R_{r_c}}$$, $$poly_{R_{o_1}}(x)$$,..., $$poly_{R_{o_c}}(x)$$ using Lagrange interpolation. Note that each input and output are $$w-$$bits and each of their chunk ($$R_{l_j}$$, $$R_{r_j}$$ and $$R_{o_j}, $$j=1,2,...,c$$) are $$\frac{w}{c}-$$bits.   


 The polynomial $$poly_{R_{l_j}}(x)$$, $$j=1,2,..,c$$ is constructed such that passes through points $$(g^i, v_{R_{l_{ij}}})$$, $$i=1,2,...,s$$, where $$v_{R_{l_{ij}}}$$ is value of $$j^{th}$$ chunk of the left input in line $$i$$. 

 The polynomial $$poly_{R_{r_j}}(x)$$, $$j=1,2,..,c$$ is constructed such that passes through points $$(g^i, v_{R_{r_{ij}}})$$, $$i=1,2,...,s$$, where $$v_{R_{r_{ij}}}$$ is value of $$j^{th}$$ chunk of the right input in line $$i$$.  

 
  The polynomial $$poly_{R_{o_j}}(x)$$, $$j=1,2,..,c$$ is constructed such that passes through points $$(g^i, v_{R_{o_{ij}}})$$, $$i=1,2,...,s$$, where $$v_{R_{o_{ij}}}$$ is value of $$j^{th}$$ chunk of the output in line $$i$$. 

1-2 The Prover commits to $$3c$$ constructed polynomials using KZG polynomial commitment schema. These commitments are shown as $$Com_{poly_{R_{l_1}}}^{kzg}$$,..., $$Com^{kzg}_{poly_{R_{l_c}}}$$, $$Com^{kzg}_{poly_{R_{r_1}}}$$,..., $$Com^{kzg}_{poly_{R_{r_c}}}$$, $$Com^{kzg}_{poly_{R_{o_1}}}$$,..., $$Com^{kzg}_{poly_{R_{o_c}}}$$.

   
2- The Verifier selects a random number $$r\in\{1,2,...,s\}$$ and sends it to the Prover.