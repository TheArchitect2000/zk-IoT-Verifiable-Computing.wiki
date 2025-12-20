Verify($$\mathbb{F_p}$$, $$Com=(Com_0,Com_1)$$, $$\pi$$): This function outputs $$1$$ if

1. $$e(Com_0-[num_{R_{l_r}}+num_{R_{r_r}}+num_{R_{o_r}}]_1,[1]_1)==e(\pi_4,[x-g^r]_1)$$, where $$[x^i]_1=pk(i)=g\tau^i (mod\hspace{2mm}p)$$. Therefore for each $$a\in\mathbb{R}$$, $$[a]_1=[ax^0]_1=a[x^0]_1=a\hspace{1mm}pk(0)=ag$$. This equality is check by using commitment in blockchain.

2. $$e(Com_1-[id_{opcode_r}]_1,[1]_1)==e(\pi_6,[x-g^r]_1)$$, where $$[x-g^r]_1=[x]_1-[g^r]_1=pk(1)-g^rpk(0)$$. This equality is check by using commitment in blockchain.


3. $$e(\pi_1-[v_{R_{l_{r1}}}+v_{R_{l_{r2}}}+...+v_{R_{o_{rc}}}]_1,[1]_1)==e(\pi_13,[x-g^r]_1)$$. 

This equality is check by using commitment to execution sent by the Prover.

4. $$v_{R_{l_{rj}}}$$, $$v_{R_{r_{rj}}}$$ and $$v_{R_{o_{rj}}}$$ are in row $$id_j=v_{R_{l_{rj}}}\times 2^{\frac{w}{c}}+v_{R_{r_{rj}}}$$ of sub-lookup table $$T_{id_{instruction_r}j}$$ for $$j=1,2,..,c$$.

5. $$\pi_2==\sum_{j=1}^{c} 2^{\frac{w}{c}(j-1)} \pi_{2c+6+j}$$