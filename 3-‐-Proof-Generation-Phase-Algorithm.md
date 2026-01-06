Proof($$\mathbb{F_p}$$, $$pk$$, program, $$X$$), where $$X$$ is initial values of registers. This function outputs vector $$\pi$$ that is calculated in following stages: 

1- The Prover executes program and commits to execution as following:

1-1- The Prover constructs $$3c$$ polynomials $$poly_{v_{R_l^{(1)}}}^{prover}(x)$$,..., $$poly_{v_{R_l^{(c)}}}^{prover}(x)$$, $$poly_{v_{R_r^{(1)}}}^{prover}(x)$$,..., $$poly_{v_{R_r^{(c)}}}^{prover}(x)$$, $$poly_{v_{R_o^{(1)}}}^{prover}(x)$$,..., $$poly_{v_{R_o^{(c)}}}^{prover}(x)$$ using Lagrange interpolation. Note that each input and output are $$w$$-bits and each of their chunks ($$R_l^{(j)}$$, $$R_r^{(j)}$$ and $$R_o^{(j)}$$, $$j=1,2,...,c$$) are $$\frac{w}{c}$$-bits. These polynomials are constructed on chunks. Also, the Prover constructs $$c$$ polynomials $$poly_{carry_{in}^{(1)}}^{prover}(x)$$,..., $$poly_{carry_{in}^{(c)}}^{prover}(x)$$ and $$c$$ polynomials $$poly_{carry_{out}^{(1)}}^{prover}(x)$$,..., $$poly_{carry_{out}^{(c)}}^{prover}(x)$$ by using lines with instruction "sum". Also, the Prover constructs $$c$$ polynomials $$poly_{borrow_{in}^{(1)}}^{prover}(x)$$,..., $$poly_{borrow_{in}^{(c)}}^{prover}(x)$$ and $$c$$ polynomials $$poly_{borrow_{out}^{(1)}}^{prover}(x)$$,..., $$poly_{borrow_{out}^{(c)}}^{prover}(x)$$ by using lines with instruction "sub". 


 The polynomial $$poly_{v_{R_l^{(j)}}}^{prover}(x)$$, $$j=1,2,..,c$$ is constructed such that passes through points $$(g^i, v_{R_{l_{ij}}})$$, $$i=1,2,...,s$$, where $$v_{R_{l_{ij}}}$$ is value of $$j^{th}$$ chunk of the left input in line $$i$$. 

 The polynomial $$poly_{v_{R_r^{(j)}}}^{prover}(x)$$, $$j=1,2,..,c$$ is constructed such that passes through points $$(g^i, v_{R_{r_{ij}}})$$, $$i=1,2,...,s$$, where $$v_{R_{r_{ij}}}$$ is value of $$j^{th}$$ chunk of the right input in line $$i$$.  

 
  The polynomial $$poly_{v_{R_o^{(j)}}}^{prover}(x)$$, $$j=1,2,..,c$$ is constructed such that passes through points $$(g^i, v_{R_{o_{ij}}})$$, $$i=1,2,...,s$$, where $$v_{R_{o_{ij}}}$$ is value of $$j^{th}$$ chunk of the output in line $$i$$. 


The polynomial $$poly_{carry_{in}^{(j)}}^{prover}(x)$$, $$j=1,2,..,c$$  is constructed such that passes through points $$(g^i, carry_{in_{ij}})$$, $$i=1,2,...,s$$, where $$carry_{in_{ij}}$$ is value of $$carry_{in}$$ in $$j^{th}$$ chunk of instruction(left input, right input and output) in line $$i$$. $$carry_{in_{ij}}$$ only for lines with instruction $$sum$$ can be nonzero.

 
The polynomial $$poly_{carry_{out}^{(j)}}^{prover}(x)$$, $$j=1,2,..,c$$  is constructed such that passes through points $$(g^i, carry_{out_{ij}})$$, $$i=1,2,...,s$$, where $$carry_{out_{ij}}$$ is value of $$carry_{out}$$ in $$j^{th}$$ chunk of instruction(left input, right input and output) in line $$i$$. $$carry_{out_{ij}}$$ only for lines with instruction $$sum$$ can be nonzero. 

The polynomial $$poly_{borrow_{in}^{(j)}}^{prover}(x)$$, $$j=1,2,..,c$$  is constructed such that passes through points $$(g^i, borrow_{in_{ij}})$$, $$i=1,2,...,s$$, where $$borrow_{in_{ij}}$$ is value of $$borrow_{in}$$ in $$j^{th}$$ chunk of instruction(left input, right input and output) in line $$i$$. $$borrow_{in_{ij}}$$ only for lines with instruction $$sub$$ can be nonzero.

 
The polynomial $$poly_{borrow_{out}^{(j)}}^{prover}(x)$$, $$j=1,2,..,c$$  is constructed such that passes through points $$(g^i, borrow_{out_{ij}})$$, $$i=1,2,...,s$$, where $$borrow_{out_{ij}}$$ is value of $$borrow_{out}$$ in $$j^{th}$$ chunk of instruction(left input, right input and output) in line $$i$$. $$borrow_{out_{ij}}$$ only for lines with instruction $$sub$$ can be nonzero. 

1-2- The Prover commits to $$7c$$ constructed polynomials using KZG polynomial commitment schema. These commitments are shown as $$Com_{poly_{v_{R_l^{(1)}}}^{prover}}^{kzg}$$,..., $$Com_{poly_{v_{R_l^{(c)}}}^{prover}}^{kzg}$$, $$Com_{poly_{v_{R_r^{(1)}}}^{prover}}^{kzg}$$,..., $$Com_{poly_{v_{R_r^{(c)}}}^{prover}}^{kzg}$$, $$Com_{poly_{v_{R_o^{(1)}}}^{prover}}^{kzg}$$,..., $$Com_{poly_{v_{R_o^{(c)}}}^{prover}}^{kzg}$$, $$Com_{poly_{carry_{in}^{(1)}}^{prover}}^{kzg}$$,..., $$Com_{poly_{carry_{in}^{(c)}}^{prover}}^{kzg}$$, $$Com_{poly_{carry_{out}^{(1)}}^{prover}}^{kzg}$$,..., $$Com_{poly_{carry_{out}^{(c)}}^{prover}}^{kzg}$$, $$Com_{poly_{borrow_{in}^{(1)}}^{prover}}^{kzg}$$,..., $$Com_{poly_{borrow_{in}^{(c)}}^{prover}}^{kzg}$$, $$Com_{poly_{borrow_{out}^{(1)}}^{prover}}^{kzg}$$,..., $$Com_{poly_{borrow_{out}^{(c)}}^{prover}}^{kzg}$$

1-3- The Prover sends $$\pi_1=Com_{poly_{v_{R_l^{(1)}}}^{prover}}^{kzg}+....+Com_{poly_{v_{R_o^{(c)}}}^{prover}}^{kzg}+Com_{poly_{carry_{in}^{(1)}}^{prover}}^{kzg}+...+Com_{poly_{borrow_{out}^{(c)}}^{prover}}^{kzg}$$ to the Verifier.
   
2- The Verifier selects a random number $$r \in \{1,2,...,s \} $$ and sends it to the Prover.

3- If $$id_{instruction_r}=4$$, for each $$j=1,2,..,c$$, the Prover calculates $$Q_{carry}^{(j)}(x)=poly_{carry_{out}^{(j)}}^{prover}(x)-poly_{carry_{in}^{(j)}}^{prover}(gx)$$ and sends $$\pi^{(j)}=Com_{Q_{carry^{(j)}}^{prover}}^{kzg}$$ and if $$id_{instruction_r}=5$$, for each $$j=1,2,..,c$$, the Prover calculates $$Q_{borrow}^{(j)}(x)=poly_{borrow_{out}^{(j)}}^{prover}(x)-poly_{borrow_{in}^{(j)}}^{prover}(gx)$$ and sends $$\pi^{(j)}  =Com_{Q_{borrow^{(j)}}^{prover}}^{kzg}$$

4- The Prover sends value $$\pi_2=v$$, where $$v$$ is value of output register in line $$r$$.

5- The Prover wants to prove that line $$r$$ of program is read correctly. To prove this, the Prover should prove that $$poly_{R_l}^{prover}(g^r)=num_{R_{l_r}}$$, $$poly_{R_r}^{prover}(g^r)=num_{R_{r_r}}$$, $$poly_{R_o}^{prover}(g^r)=num_{R_{o_r}}$$ and $$poly_{instruction}^{prover}(g^r)=id_{instruction_r}$$. To do that, the Prover do the following stages:

5-1- The Prover constructs polynomials  $$poly_{R_l}^{prover}(x)$$, $$poly_{R_r}^{prover}(x)$$, $$poly_{R_o}^{prover}(x)$$, $$poly_{instruction}^{prover}(x)$$.

5-2- The Prover constructs two polynomials $$p_0(x)=poly_{R_l}^{prover}(x)+poly_{R_r}^{prover}(x)+poly_{R_o}^{prover}(x)$$ and $$p_1(x)=poly_{instruction}^{prover}(x)$$.

5-3- The Prover constructs $$q_0(x)=\frac{p_0(x)-(num_{R_{l_r}}+num_{R_{r_r}}+num_{R_{o_r}})}{x-g^r} $$ and $$q_1(x)=\frac{p_1(x)-id_{instruction_r}}{x-g^r}$$.

5-4- The Prover sends proofs $$\pi_3=num_{R_{l_r}}+num_{R_{r_r}}+num_{R_{o_r}}$$, $$\pi_4=Com_{q_0}^{kzg}$$, $$\pi_5=id_{instruction_r}$$ and $$\pi_6=Com_{q_1}^{kzg}$$ to the Verifier.

6- Also, the Prover should send values of the registers in line $$r$$ along with a proof for them. To this work, the Prover sends  $$\pi_7=v_{R_{l_{r1}}}$$,..., $$\pi_{c+6}=v_{R_{l_{rc}}}$$, $$\pi_{c+7}=v_{R_{r_{r_1}}}$$,..., $$\pi_{2c+6}=v_{R_{r_{rc}}}$$, $$\pi_{2c+7}=v_{R_{o_{r1}}}$$,..., $$\pi_{3c+6}=v_{R_{o_{rc}}}$$ and if $$\pi_5=id_{sum}$$, then $$\pi_{3c+7}=carry_{in_{r1}}$$,..., $$\pi_{4c+6}=carry_{in_{rc}}$$, $$\pi_{4c+7}=carry_{out_{r1}}$$,..., $$\pi_{5c+6}=carry_{out_{rc}}$$ and if $$\pi_5=id_{sub}$$, then  $$\pi_{3c+7}=borrow_{in_{r1}}$$,..., $$\pi_{4c+6}=borrow_{in_{rc}}$$, $$\pi_{4c+7}=borrow_{out_{r1}}$$,..., $$\pi_{5c+6}=borrow_{out_{rc}}$$, along with the following proof:

$$\pi_{5c+7}=Com_{q_2}^{kzg}$$ where

if $$\pi_5=4$$

$$q_2(x)=\frac{p_2(x)-(v_{R_{l_{r1}}}+...+v_{R_{o_{rc}}}+ carry_{in_{r1}}+...+ carry_{out_{rc}})}{x-g^r}$$, 
$$p_2(x)= poly_{v_{R_{l_1}}}^{prover}(x)+...+poly_{v_{R_{o_c}}}^{prover}(x)+poly_{carry_{in}^{(1)}}^{prover}(x)+...+poly_{carry_{out}^{(c)}}^{prover}(x)$$

if $$\pi_5=5$$

$$q_2(x)=\frac{p_2(x)-(v_{R_{l_{r1}}}+...+v_{R_{o_{rc}}}+ borrow_{in_{r1}}+...+ borrow_{out_{rc}})}{x-g^r}$$, 
$$p_2(x)= poly_{v_{R_{l_1}}}^{prover}(x)+...+poly_{v_{R_{o_c}}}^{prover}(x)+poly_{borrow_{in}^{(1)}}^{prover}(x)+...+poly_{borrow_{out}^{(c)}}^{prover}(x)$$

and if $$\pi_5\in \{1,2,3\}$$, then $$\pi_{3c+7}=Com_{q_2}^{kzg}$$ where

$$q_2(x)=\frac{p_2(x)-(v_{R_{l_{r1}}}+...+v_{R_{o_{rc}}})}{x-g^r}$$, 
$$p_2(x)= poly_{v_{R_{l_1}}}^{prover}(x)+...+poly_{v_{R_{o_c}}}^{prover}(x)$$

The output of this phase is $$\pi=(\pi^{(1)},..., \pi^{(c)}, \pi_1,\pi_2,...,\pi_{5c+7})$$ if $$id_{instruction_r}\in \{4,5\}$$ and the output is  $$\pi=(\pi_1,\pi_2,...,\pi_{3c+7})$$ if $$id_{instruction_r}\in\{1,2,3\}$$ where

$$\pi_1=Com_{poly_{v_{R_l^{(1)}}}^{prover}}^{kzg}+....+Com_{poly_{v_{R_o^{(c)}}}^{prover}}^{kzg}+Com_{poly_{carry_{in}^{(1)}}^{prover}}^{kzg}+...+Com_{poly_{borrow_{out}^{(c)}}^{prover}}^{kzg},\hspace{2mm}\pi_2=v,\hspace{2mm}\pi_3=num_{R_{l_r}}+num_{R_{r_r}}+num_{R_{o_r}}$$

$$\pi_4=Com_{q_0}^{kzg},\hspace{2mm}\pi_5=id_{instruction_r},\hspace{2mm}\pi_6=Com_{q_1}^{kzg},\hspace{2mm}\pi_7=v_{R_{l_{r1}}},...,\hspace{2mm}\pi_{c+6}=v_{R_{l_{rc}}},\hspace{2mm}\pi_{c+7}=v_{R_{r_{r1}}},...,\hspace{2mm}\pi_{2c+6}=v_{R_{r_{rc}}},$$

$$\pi_{2c+7}=v_{R_{o_{r1}}},...,\hspace{2mm}\pi_{3c+6}=v_{R_{o_{rc}}},$$

if $$\pi_5=id_{instruction_r}=4$$, then $$\pi_{3c+7}=carry_{in_{r1}},...,\pi_{4c+6}=carry_{in_{rc}},\pi_{4c+7}=carry_{out_{r1}},..., \pi_{5c+6}=carry_{out_{rc}}$$ and if $$\pi_5=id_{instruction_r}=5$$, then  $$\pi_{3c+7}=borrow_{in_{r1}},..., \pi_{4c+6}=borrow_{in_{rc}}, \pi_{4c+7}=borrow_{out_{r1}},..., \pi_{5c+6}=borrow_{out_{rc}}$$. 

Also, if $$\pi_5=id_{instruction_r}\in \{1,2,3\}$$, then $$\pi_{3c+7}=Com_{q_2}^{kzg}$$ and if $$\pi_5=id_{instruction_r}\in \{4,5\}$$, then $$\pi_{5c+7}=Com_{q_2}^{kzg}$$, where $$q_2(x)$$ is defined in step 6.  


 