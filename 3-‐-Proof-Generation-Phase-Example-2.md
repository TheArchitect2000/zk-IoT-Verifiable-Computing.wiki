Proof($$\mathbb{F_17}$$, program, $$X$$)

Assume, have $$5$$ $$4$$-bits registers that have initial values $$R_1^{(initiate)}=4$$, $$R_2^{(initiate)}=5$$, $$R_3^{(initiate)}=3$$, $$R_4^{(initiate)}=1$$ and $$R_5^{(initiate)}=2$$. Therefore, $$X=(4,5,3,1,2)$$.

1- The Prover executes program and commits to execution as following:

1-1 The Prover constructs $$6$$ polynomials $$poly_{v_{R_l^{(1)}}}^{prover}(x)$$, $$poly_{v_{R_l^{(2)}}}^{prover}(x)$$, $$poly_{v_{R_r^{(1)}}}^{prover}(x)$$, $$poly_{v_{R_r^{(2)}}}^{prover}(x)$$, $$poly_{v_{R_o^{(1)}}}^{prover}(x)$$, $$poly_{v_{R_o^{(2)}}}^{prover}(x)$$ using Lagrange interpolation for logical instructions and for instruction "sum", in addition to these $$6$$ polynomials, $$4$$ polynomials $$poly_{carry_{in}^{(1)}}^{prover}(x)$$, $$poly_{carry_{in}^{(2)}}^{prover}(x)$$, $$poly_{carry_{out}^{(1)}}^{prover}(x)$$ and $$poly_{carry_{out}^{(2)}}^{prover}(x)$$. Also, for instruction "sub", in addition to these $$6$$ polynomials, $$4$$ polynomials $$poly_{borrow_{in}^{(1)}}^{prover}(x)$$, $$poly_{borrow_{in}^{(2)}}^{prover}(x)$$, $$poly_{borrow_{out}^{(1)}}^{prover}(x)$$ and $$poly_{borrow_{out}^{(2)}}^{prover}(x)$$. These polynomials are constructed on $$2$$-bits chunks.   


The polynomial $$poly_{v_{R_l^{(1)}}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{l_{11}}})=(3,2)$$, $$(g^2, v_{R_{l_{21}}})=(2,2)$$, $$(g^3, v_{R_{l_{31}}})=(6,2)$$, $$(g^4, v_{R_{l_{41}}})=(4,3)$$, where $$v_{R_{l_{i1}}}$$ is value of the first chunk of the left input in line $$i$$. Therefore, $$poly_{v_{R_l^{(1)}}}^{prover}(x)=2L_1(x)+2L_2(x)+2L_3(x)+3L_4(x)=5x^3+x^2+5x+4$$.

The polynomial $$poly_{v_{R_l^{(2)}}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{l_{12}}})=(3,0)$$, $$(g^2, v_{R_{l_{22}}})=(2,0)$$, $$(g^3, v_{R_{l_{32}}})=(6,0)$$, $$(g^4, v_{R_{l_{42}}})=(4,0)$$, where $$v_{R_{l_{i2}}}$$ is value of the second chunk of the left input in line $$i$$. Therefore, $$poly_{v_{R_l^{(2)}}}^{prover}(x)=0L_1(x)+0L_2(x)+0L_3(x)+0L_4(x)=0$$.


 The polynomial $$poly_{v_{R_r^{(1)}}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{r_{11}}})=(3,2)$$, $$(g^2, v_{R_{r_{21}}})=(2,3)$$, $$(g^3, v_{R_{r_{31}}})=(6,1)$$, $$(g^4, v_{R_{r_{41}}})=(4,1)$$,, where $$v_{R_{r_{i1}}}$$ is value of the first chunk of the right input in line $$i$$. Therefore, $$poly_{v_{R_r^{(1)}}}^{prover}(x)=2L_1(x)+3L_2(x)+L_3(x)+L_4(x)=3x^3+x^2+3$$. 

 The polynomial $$poly_{v_{R_r^{(2)}}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{r_{12}}})=(3,0)$$, $$(g^2, v_{R_{r_{22}}})=(2,0)$$, $$(g^3, v_{R_{r_{32}}})=(6,1)$$, $$(g^4, v_{R_{r_{42}}})=(4,1)$$, where $$v_{R_{r_{i2}}}$$ is value of the second chunk of the right input in line $$i$$. Therefore, $$poly_{v_{R_r^{(2)}}}^{prover}(x)=0L_1(x)+0L_2(x)+L_3(x)+L_4(x)=3x^3+5x^2+2x+1$$.
 
  The polynomial $$poly_{v_{R_o^{(1)}}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{o_{11}}})=(3,2)$$, $$(g^2, v_{R_{r_{21}}})=(2,3)$$, $$(g^3, v_{R_{r_{31}}})=(6,0)$$, $$(g^4, v_{R_{r_{41}}})=(4,2)$$,  where $$v_{R_{o_{i1}}}$$ is value of the first chunk of the output in line $$i$$. Therefore, $$poly_{v_{R_o^{(1)}}}^{prover}(x)=2L_1(x)+3L_2(x)+2L_4(x)=3x^3+5x^2+x+6$$. 

The polynomial $$poly_{v_{R_o^{(2)}}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{o_{12}}})=(3,0)$$, $$(g^2, v_{R_{r_{22}}})=(2,0)$$, $$(g^3, v_{R_{r_{32}}})=(6,0)$$, $$(g^4, v_{R_{r_{42}}})=(4,1)$$,  where $$v_{R_{o_{i2}}}$$ is value of the second chunk of the output in line $$i$$. Therefore, $$poly_{v_{R_o^{(2)}}}^{prover}(x)=L_4(x)=5x^3+x^2+5x+2$$. 

1-2 The Prover commits to $$6$$ constructed polynomials using KZG polynomial commitment schema. These commitments are shown as 

$$Com_{poly_{v_{R_l^{(1)}}}^{prover}}^{kzg}=5pk(3)+pk(2)+5pk(1)+4pk(0)=62\equiv 6 (mod\hspace{2mm}7)$$, 

$$Com_{poly_{v_{R_l^{(2)}}}^{prover}}^{kzg}=0$$,

$$Com_{poly_{v_{R_r^{(1)}}}^{prover}}^{kzg}=3pk(3)+pk(2)+3pk(0)=23\equiv 2 (mod\hspace{2mm}7)$$, 

$$Com_{poly_{v_{R_r^{(2)}}}^{prover}}^{kzg}=3pk(3)+5pk(2)+2pk(1)+pk(0)=49\equiv 0(mod\hspace{2mm}7)$$, 

$$Com_{poly_{v_{R_o^{(1)}}}^{prover}}^{kzg}=3pk(3)+5pk(2)+pk(1)+6pk(0)=58\equiv 2(mod\hspace{2mm}7)$$,

 $$Com_{poly_{v_{R_o^{(2)}}}^{prover}}^{kzg}=5pk(3)+pk(2)+5pk(1)+2pk(0)=56\equiv 0 (mod\hspace{2mm}7)$$.

1-3 The Prover sends $$\pi_1=Com_{poly_{v_{R_l^{(1)}}}^{prover}}^{kzg}+....+Com_{poly_{v_{R_o^{(2)}}}^{prover}}^{kzg}=10\equiv 3(mod\hspace{2mm}7)$$ to the Verifier.
   
2- The Verifier selects a random number $$r\in {1,2,3,4\}$$, for example $$r=2$$ and sends it to the Prover.

3- The Prover sends value $$\pi_2=v=3$$, where $$v$$ is value of output register in line $$2$$.

4- The Prover wants to prove that line $$2$$ of program is read correctly. To prove this, the Prover should prove that $$poly_{R_l}^{prover}(g^2=2)=num_{R_{l_2}}=3$$, $$poly_{R_r}^{prover}(g^2=2)=num_{R_{r_2}}=4$$, $$poly_{R_o}^{prover}(g^2=2)=num_{R_{o_2}}=2$$ and $$poly_{instruction}^{prover}(g^2=2)=id_{instruction_2}=id_{or}=2$$. To do that, the Prover do the following stages:

4-1 The Prover constructs polynomials  $$poly_{R_l}^{prover}(x)=x^3+2x^2+5x+5$$, $$poly_{R_r}^{prover}(x)=5x^3+2x^2+6x$$, $$poly_{R_o}^{prover}(x)=3x^3+3x^2+4x$$, $$poly_{instruction}^{prover}(x)=2x^3+x^2+5x$$.

4-2 The Prover constructs two polynomials $$p_0(x)=poly_{R_l}^{prover}(x)+poly_{R_r}^{prover}(x)+poly_{R_o}^{prover}(x)=2x^3+x+5$$ and $$p_1(x)=poly_{instruction}^{prover}(x)=2x^3+x^2+5x$$.

4-3 The Prover constructs $$q_0(x)=\frac{p_0(x)-(num_{R_{l_2}}+num_{R_{r_2}}+num_{R_{o_2}})}{x-g^2}=\frac{2x^3+x+5-(3+4+2)}{x-2}=2x^2+4x+2 $$ and $$q_1(x)=\frac{p_1(x)-id_{instruction_2}}{x-g^2}=\frac{2x^3+x^2+5x-2}{x-2}=2x^2+5x+1$$.

4-4 The Prover sends proofs $$\pi_3=num_{R_{l_2}}+num_{R_{r_2}}+num_{R_{o_2}}=3+4+2=9\equiv 2(mod\hspace{2mm}7)$$, $$\pi_4=Com_{q_0}^{kzg}=2pk(2)+4pk(1)+2pk(0)=40\equiv 5(mod\hspace{2mm}7)$$, $$\pi_5=id_{instruction_2}=id_{or}=2$$ and $$\pi_6=Com_{q_1}^{kzg}=2pk(2)+5pk(1)+pk(0)=37\equiv 2(mod\hspace{2mm}7)$$ to the Verifier.

5- Also, the Prover should send values of the registers in line $$2$$ along with a proof for them. To this work, the Prover sends values $$\pi_7=v_{R_{l_{21}}}=2$$, $$\pi_8=v_{R_{l_{22}}}=0$$, $$\pi_9=v_{R_{r_{21}}}=3$$, $$\pi_{10}=v_{R_{r_{22}}}=0$$, $$\pi_{11}=v_{R_{o_{21}}}=3$$, $$\pi_{12}=v_{R_{o_{22}}}=0$$ along with the following proof:

$$\pi_{13}=Com_{q_2}^{kzg}$$ where

$$q_2(x)=\frac{p_2(x)-(v_{R_{l_{21}}}+...+v_{R_{o_{22}}})}{x-g^2}$$,
$$p_2(x)= poly_{v_{R_{l_1}}}^{prover}(x)+...+poly_{v_{R_{o_2}}}^{prover}(x)$$
Therefore, $$p_2(x)=5x^3+6x^2+6x+2$$, $$q_2(x)=\frac{5x^3+6x^2+6x+2-(2+3+2)}{x-2}=5x^2+2x+3$$ and therefore, $$\pi_{13}=Com_{q_2}^{kzg}=5pk(2)+2pk(1)+3pk(0)=46\equiv 4(mod\hspace{2mm}7)$$

The output of this phase is $$\pi=(\pi_1,\pi_2,...,\pi_{13})=(3,2,2,5,2,2,2,0,3,0,3,0,4)$$. 



 