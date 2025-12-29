Proof($$\mathbb{F_17}$$, $$pk$$, program, $$X$$)

Assume, have $$5$$ $$4$$-bits registers that have initial values $$R_1^{(initiate)}=4$$, $$R_2^{(initiate)}=5$$, $$R_3^{(initiate)}=3$$, $$R_4^{(initiate)}=1$$ and $$R_5^{(initiate)}=2$$. Therefore, $$X=(4,5,3,1,2)$$.

1- The Prover executes program and commits to execution as following:

1-1 The Prover constructs $$6$$ polynomials $$poly_{v_{R_l^{(1)}}}^{prover}(x)$$, $$poly_{v_{R_l^{(2)}}}^{prover}(x)$$, $$poly_{v_{R_r^{(1)}}}^{prover}(x)$$, $$poly_{v_{R_r^{(2)}}}^{prover}(x)$$, $$poly_{v_{R_o^{(1)}}}^{prover}(x)$$, $$poly_{v_{R_o^{(2)}}}^{prover}(x)$$ using all lines and  $$4$$ polynomials $$poly_{carry_{in}^{(1)}}^{prover}(x)$$, $$poly_{carry_{in}^{(2)}}^{prover}(x)$$, $$poly_{carry_{out}^{(1)}}^{prover}(x)$$ and $$poly_{carry_{out}^{(2)}}^{prover}(x)$$ by using lines with instruction "sum". Also, $$4$$ polynomials $$poly_{borrow_{in}^{(1)}}^{prover}(x)$$, $$poly_{borrow_{in}^{(2)}}^{prover}(x)$$, $$poly_{borrow_{out}^{(1)}}^{prover}(x)$$ and $$poly_{borrow_{out}^{(2)}}^{prover}(x)$$ by using lines with instruction "sub". These polynomials are constructed on $$2$$-bits chunks.   


The polynomial $$poly_{v_{R_l^{(1)}}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{l_{11}}})=(3,1)$$, $$(g^2, v_{R_{l_{21}}})=(9,3)$$, $$(g^3, v_{R_{l_{31}}})=(10,2)$$, $$(g^4, v_{R_{l_{41}}})=(13,3)$$, where $$v_{R_{l_{i1}}}$$ is value of the first chunk of the left input in line $$i$$. Therefore, $$poly_{v_{R_l^{(1)}}}^{prover}(x)=L_1(x)+3L_2(x)+2L_3(x)+3L_4(x)=16x^3+4x^2+7x+5$$.

The polynomial $$poly_{v_{R_l^{(2)}}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{l_{12}}})=(3,1)$$, $$(g^2, v_{R_{l_{22}}})=(9,0)$$, $$(g^3, v_{R_{l_{32}}})=(10,0)$$, $$(g^4, v_{R_{l_{42}}})=(13,0)$$, where $$v_{R_{l_{i2}}}$$ is value of the second chunk of the left input in line $$i$$. Therefore, $$poly_{v_{R_l^{(2)}}}^{prover}(x)=L_1(x)+0L_2(x)+0L_3(x)+0L_4(x)=7x^3+14x^2+13x+4$$.


 The polynomial $$poly_{v_{R_r^{(1)}}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{r_{11}}})=(3,3)$$, $$(g^2, v_{R_{r_{21}}})=(9,1)$$, $$(g^3, v_{R_{r_{31}}})=(10,0)$$, $$(g^4, v_{R_{r_{41}}})=(13,1)$$,, where $$v_{R_{r_{i1}}}$$ is value of the first chunk of the right input in line $$i$$. Therefore, $$poly_{v_{R_r^{(1)}}}^{prover}(x)=3L_1(x)+L_2(x)+0L_3(x)+L_4(x)=10x^3+9x^2+8x+2$$. 

 The polynomial $$poly_{v_{R_r^{(2)}}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{r_{12}}})=(3,0)$$, $$(g^2, v_{R_{r_{22}}})=(9,0)$$, $$(g^3, v_{R_{r_{32}}})=(10,2)$$, $$(g^4, v_{R_{r_{42}}})=(13,0)$$, where $$v_{R_{r_{i2}}}$$ is value of the second chunk of the right input in line $$i$$. Therefore, $$poly_{v_{R_r^{(2)}}}^{prover}(x)=0L_1(x)+0L_2(x)+2L_3(x)+0L_4(x)=8x^3+4x^2+2x+14$$.
 
  The polynomial $$poly_{v_{R_o^{(1)}}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{o_{11}}})=(3,0)$$, $$(g^2, v_{R_{r_{21}}})=(9,3)$$, $$(g^3, v_{R_{r_{31}}})=(10,2)$$, $$(g^4, v_{R_{r_{41}}})=(13,1)$$,  where $$v_{R_{o_{i1}}}$$ is value of the first chunk of the output in line $$i$$. Therefore, $$poly_{v_{R_o^{(1)}}}^{prover}(x)=0L_1(x)+3L_2(x)+2L_3(x)+L_4(x)=7x^3+6x+14$$. 

The polynomial $$poly_{v_{R_o^{(2)}}}^{prover}(x)$$ is constructed such that passes through points $$(g, v_{R_{o_{12}}})=(3,2)$$, $$(g^2, v_{R_{r_{22}}})=(9,0)$$, $$(g^3, v_{R_{r_{32}}})=(10,0)$$, $$(g^4, v_{R_{r_{42}}})=(13,0)$$,  where $$v_{R_{o_{i2}}}$$ is value of the second chunk of the output in line $$i$$. Therefore, $$poly_{v_{R_o^{(2)}}}^{prover}(x)=2L_1(x)+0L_2(x)+0L_3(x)+0L_4(x)=14x^3+11x^2+9x+8$$. 

The polynomial $$poly_{carry_{in}^{(1)}}^{prover}(x)$$ is constructed such that passes through points $$(g,1)=(3,1)$$, $$(g^2,0)=(9,0)$$, $$(g^3,0)=(10,0)$$ and $$(g^4,0)=(13,0)$$. Therefore, $$poly_{carry_{in}^{(1)}}^{prover}(x)=L_1(x)+0L_2(x)+0L_3(x)+0L_4(x)=7x^3+14x^2+13x+4$$

The polynomial $$poly_{carry_{in}^{(2)}}^{prover}(x)$$ is constructed such that passes through points $$(g,0)=(3,0)$$, $$(g^2,0)=(9,0)$$, $$(g^3,0)=(10,0)$$ and $$(g^4,0)=(13,0)$$. Therefore, $$poly_{carry_{in}^{(2)}}^{prover}(x)=0L_1(x)+0L_2(x)+0L_3(x)+0L_4(x)=0$$

The polynomial $$poly_{carry_{out}^{(1)}}^{prover}(x)$$ is constructed such that passes through points $$(g,0)=(3,0)$$, $$(g^2,0)=(9,0)$$, $$(g^3,0)=(10,0)$$ and $$(g^4,0)=(13,0)$$. Therefore, $$poly_{carry_{out}^{(1)}}^{prover}(x)=0L_1(x)+0L_2(x)+0L_3(x)+0L_4(x)=0$$

The polynomial $$poly_{carry_{out}^{(2)}}^{prover}(x)$$ is constructed such that passes through points $$(g,1)=(3,1)$$, $$(g^2,0)=(9,0)$$, $$(g^3,0)=(10,0)$$ and $$(g^4,0)=(13,0)$$. Therefore, $$poly_{carry_{out}^{(2)}}^{prover}(x)=L_1(x)+0L_2(x)+0L_3(x)+0L_4(x)=7x^3+14x^2+13x+4$$

The polynomial $$poly_{borrow_{in}^{(1)}}^{prover}(x)$$ is constructed such that passes through points $$(g,0)=(3,0)$$, $$(g^2,0)=(9,0)$$, $$(g^3,0)=(10,0)$$ and $$(g^4,0)=(13,0)$$. Therefore, $$poly_{borrow_{in}^{(1)}}^{prover}(x)=0L_1(x)+0L_2(x)+0L_3(x)+0L_4(x)=0$$


The polynomial $$poly_{borrow_{in}^{(2)}}^{prover}(x)$$ is constructed such that passes through points $$(g,0)=(3,0)$$, $$(g^2,0)=(9,0)$$, $$(g^3,0)=(10,0)$$ and $$(g^4,0)=(13,0)$$. Therefore, $$poly_{borrow_{in}^{(2)}}^{prover}(x)=0L_1(x)+0L_2(x)+0L_3(x)+0L_4(x)=0$$


The polynomial $$poly_{borrow_{out}^{(1)}}^{prover}(x)$$ is constructed such that passes through points $$(g,0)=(3,0)$$, $$(g^2,0)=(9,0)$$, $$(g^3,1)=(10,1)$$ and $$(g^4,0)=(13,0)$$. Therefore, $$poly_{borrow_{out}^{(1)}}^{prover}(x)=0L_1(x)+0L_2(x)+L_3(x)+0L_4(x)=4x^3+2x^2+x+7$$


The polynomial $$poly_{borrow_{out}^{(2)}}^{prover}(x)$$ is constructed such that passes through points $$(g,0)=(3,0)$$, $$(g^2,0)=(9,0)$$, $$(g^3,0)=(10,0)$$ and $$(g^4,0)=(13,0)$$. Therefore, $$poly_{borrow_{out}^{(2)}}^{prover}(x)=0L_1(x)+0L_2(x)+0L_3(x)+0L_4(x)=0$$


1-2 The Prover commits to $$14$$ constructed polynomials using KZG polynomial commitment schema. These commitments are shown as 

$$Com_{poly_{v_{R_l^{(1)}}}^{prover}}^{kzg}=16pk(3)+4pk(2)+7pk(1)+5pk(0)=231\equiv 10(mod\hspace{2mm}17)$$, 

$$Com_{poly_{v_{R_l^{(2)}}}^{prover}}^{kzg}=7pk(3)+14pk(2)+13pk(1)+4pk(0)=281\equiv 9(mod\hspace{2mm}17)$$,

$$Com_{poly_{v_{R_r^{(1)}}}^{prover}}^{kzg}=10pk(3)+9pk(2)+8pk(1)+2pk(0)=227\equiv  6(mod\hspace{2mm}17)$$, 

$$Com_{poly_{v_{R_r^{(2)}}}^{prover}}^{kzg}=8pk(3)+4pk(2)+2pk(1)+14pk(0)=166\equiv 13(mod\hspace{2mm}17)$$, 

$$Com_{poly_{v_{R_o^{(1)}}}^{prover}}^{kzg}=7pk(3)+6pk(1)+14pk(0)=129\equiv 10(mod\hspace{2mm}17)$$,

 $$Com_{poly_{v_{R_o^{(2)}}}^{prover}}^{kzg}=14pk(3)+11pk(2)+9pk(1)+8pk(0)=307\equiv 1(mod\hspace{2mm}17)$$.

$$Com_{poly_{carry_{in}^{(1)}}^{prover}}^{kzg}=7pk(3)+14pk(2)+13pk(1)+4pk(0)=281\equiv 9(mod\hspace{2mm}17)$$.

$$Com_{poly_{carry_{in}^{(2)}}^{prover}}^{kzg}=0pk(3)+0pk(2)+0pk(1)+0pk(0)=0\equiv 0(mod\hspace{2mm}17)$$.

$$Com_{poly_{carry_{out}^{(1)}}^{prover}}^{kzg}=0pk(3)+0pk(2)+0pk(1)+0pk(0)=0\equiv 0(mod\hspace{2mm}17)$$.

$$Com_{poly_{carry_{out}^{(2)}}^{prover}}^{kzg}=7pk(3)+14pk(2)+13pk(1)+4pk(0)=281\equiv 9(mod\hspace{2mm}17)$$.

$$Com_{poly_{borrow_{in}^{(1)}}^{prover}}^{kzg}=0pk(3)+0pk(2)+0pk(1)+0pk(0)=0\equiv 0(mod\hspace{2mm}17)$$.

$$Com_{poly_{borrow_{in}^{(2)}}^{prover}}^{kzg}=0pk(3)+0pk(2)+0pk(1)+0pk(0)=0\equiv 0(mod\hspace{2mm}17)$$.

$$Com_{poly_{borrow_{out}^{(1)}}^{prover}}^{kzg}=4pk(3)+2pk(2)+pk(1)+7pk(0)=83\equiv 15(mod\hspace{2mm}17)$$.

$$Com_{poly_{borrow_{out}^{(2)}}^{prover}}^{kzg}=0pk(3)+0pk(2)+0pk(1)+0pk(0)=0\equiv 0(mod\hspace{2mm}17)$$.


1-3 The Prover sends $$\pi_1=Com_{poly_{v_{R_l^{(1)}}}^{prover}}^{kzg}+....+Com_{poly_{v_{R_o^{(2)}}}^{prover}}^{kzg}+Com_{poly_{carry_{in}^{(1)}}^{prover}}^{kzg}+...+Com_{poly_{borrow_{out}^{(2)}}^{prover}}^{kzg}=51\equiv 1(mod\hspace{2mm}17)$$ to the Verifier.
   
2- The Verifier selects a random number $$r\in {1,2,3,4\}$$, for example $$r=3$$ and sends it to the Prover.

3- The Prover sends value $$\pi_2=v=2$$, where $$v$$ is value of output register in line $$3$$.

4- The Prover wants to prove that line $$3$$ of program is read correctly.  To prove this, the Prover should prove that $$poly_{R_l}^{prover}(g^3=10)=num_{R_{l_3}}=5$$, $$poly_{R_r}^{prover}(g^3=10)=num_{R_{r_3}}=1$$, $$poly_{R_o}^{prover}(g^3=10)=num_{R_{o_3}}=3$$ and $$poly_{instruction}^{prover}(g^3=10)=id_{instruction_3}=id_{sub}=5$$. To do that, the Prover do the following stages:

4-1 The Prover constructs polynomials  $$poly_{R_l}^{prover}(x)=12x^2+12x+11$$, $$poly_{R_r}^{prover}(x)=15x^3+14x^2+x+13$$, $$poly_{R_o}^{prover}(x)=13x^3+10x^2+11x+3$$, $$poly_{instruction}^{prover}(x)=11x^3+7x^2+1$$.

4-2 The Prover constructs two polynomials $$p_0(x)=poly_{R_l}^{prover}(x)+poly_{R_r}^{prover}(x)+poly_{R_o}^{prover}(x)=11x^3+2x^2+7x+10$$ and $$p_1(x)=poly_{instruction}^{prover}(x)=11x^3+7x^2+1$$.

4-3 The Prover constructs $$q_0(x)=\frac{p_0(x)-(num_{R_{l_3}}+num_{R_{r_3}}+num_{R_{o_3}})}{x-g^3}=\frac{11x^3+2x^2+7x+10-(5+1+3)}{x-10}=11x^2+10x+5 $$ and $$q_1(x)=\frac{p_1(x)-id_{instruction_3}}{x-g^3}=\frac{11x^3+7x^2+1-5}{x-10}=11x^2+15x+14$$.

4-4 The Prover sends proofs $$\pi_3=num_{R_{l_3}}+num_{R_{r_3}}+num_{R_{o_3}}=5+1+3=9\equiv 9(mod\hspace{2mm}17)$$, $$\pi_4=Com_{q_0}^{kzg}=11pk(2)+10pk(1)+5pk(0)=176\equiv 6(mod\hspace{2mm}17)$$, $$\pi_5=id_{instruction_3}=id_{sub}=5$$ and $$\pi_6=Com_{q_1}^{kzg}=11pk(2)+15pk(1)+14pk(0)=223\equiv 2(mod\hspace{2mm}17)$$ to the Verifier.

5- Also, the Prover should send values of the registers in line $$3$$ along with a proof for them. To this work, the Prover sends values $$\pi_7=v_{R_{l_{31}}}=2$$, $$\pi_8=v_{R_{l_{32}}}=0$$, $$\pi_9=v_{R_{r_{31}}}=0$$, $$\pi_{10}=v_{R_{r_{32}}}=2$$, $$\pi_{11}=v_{R_{o_{31}}}=2$$, $$\pi_{12}=v_{R_{o_{32}}}=2$$, $$\pi_{13}=borrow_{in_{31}}=0$$, $$\pi_{14}=borrow_{in_{32}}=0$$, $$\pi_{15}=borrow_{out_{31}}=0$$, $$\pi_{16}=borrow_{out_{32}}=1$$ along with the following proof:

$$\pi_{17}=Com_{q_2}^{kzg}$$ where

$$q_2(x)=\frac{p_2(x)-(v_{R_{l_{31}}}+...+v_{R_{o_{32}}}+carry_{in_{31}}+...+borrow_{out_{32}})}{x-g^3}$$,
$$p_2(x)= poly_{v_{R_{l_1}}}^{prover}(x)+...+poly_{v_{R_{o_2}}}^{prover}(x)+poly_{carry_{in}^{(1)}}^{prover}+...+poly_{borrow_{out}^{(2)}}^{prover}$$
Therefore, $$p_2(x)=12x^3+4x^2+4x+11$$, $$q_2(x)=\frac{12x^3+4x^2+4x+11-(2+0+0+2+2+0+0+0+0+0+0+0+1+0)}{x-10}=12x^2+5x+3$$ and therefore, $$\pi_{17}=Com_{q_2}^{kzg}=161\equiv 8 (mod\hspace{2mm}17)$$ 

Note that, if $$\pi_5=4$$, then $$\pi_{13}=carry_{in_{r1}}$$, $$\pi_{14}=carry_{in_{r2}}=0$$, $$\pi_{15}=carry_{out_{r1}}$$ and  $$\pi_{16}=carry_{out_{r2}}$$.

The output of this phase is $$\pi=(\pi_1,\pi_2,...,\pi_{17})=(1,2,9,6,5,2,2,0,0,2,2,0,0,0,0,1,8)$$. 



 


 