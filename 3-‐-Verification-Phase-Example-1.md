Verify($$\mathbb{F_7}$$, $$Com=(Com_0=6,Com_1=6)$$, $$\pi=(3,2,2,5,2,2,2,0,3,0,3,0,4)$$): This function outputs $$1$$ if

1. $$e(Com_0-[num_{R_{l_2}}+num_{R_{r_2}}+num_{R_{o_2}}]_1,[1]_1)== e(\pi_4,[x-g^2]_1)$$, 


where

$$e(Com_0-[num_{R_{l_2}}+num_{R_{r_2}}+num_{R_{o_2}}]_1,[1]_1)=e(6-[3+4+2]_1,[1]_1)=e(6-9pk(0),pk(0))$$

$$\hspace{5.7cm}=e(0\times 3, 1\times 3)=0\times 1 e(3,3)=0$$ 

and

$$e(\pi_4,[x-g^2]_1)=e(5,pk(1)-g^2pk(0))=e(5,0)=e(4 \times 3,0 \times 3)=4 \times 0e(3,3)=0$$. 

Therefore, this equality is true.

2. $$e(Com_1-[id_{opcode_2}]_1,[1]_1)==e(\pi_6,[x-g^2]_1)$$, where

$$e(Com_1-[id_{opcode_2}]_1,[1]_1)=e(6-2pk(0),pk(0))=e(0,3)=e(0 \times 3, 1\times 3)=0\times 1e(3,3)=0$$

and

$$e(\pi_6,[x-g^2]_1)=e(2,pk(1)-2pk(0))=e(2,0)=e(3 \times 3,0\times 0)=3\times 0e(3,3)=0$$.

Therefore, this equality is true.

3. $$e(\pi_1-[v_{R_{l_{2_1}}}+v_{R_{l_{2_2}}}+...+v_{R_{o_{2_2}}}]_1,[1]_1)==e(\pi_13,[x-g^2]_1)$$, where

$$e(\pi_1-[v_{R_{l_{2_1}}}+v_{R_{l_{2_2}}}+...+v_{R_{o_{2_2}}}]_1,[1]_1)=e(3-[2+3+3]_1,[1]_1)=e(0,3)=e(0\times 3, 1\times 3)=0\times 1e(3,3)=0$$

and

$$e(\pi_{13},[x-g^2]_1)=e(4,pk(1)-2pk(0))=e(4,0)=e(6\times 3,0\times 3)=6\times 0e(3,3)=0$$.


Therefore, this equality is true.

4. $$v_{R_{l_{2j}}}$$, $$v_{R_{r_{2j}}}$$ and $$v_{R_{o_{2j}}}$$ are in row $$id_j=v_{R_{l_{2j}}}\times 2^{2}+v_{R_{r_{2j}}}$$ of sub-lookup table $$T_{id_{instruction_2}j}=T_{2j}$$ for $$j=1,2$$.

 For $$j=1$$, $$v_{R_{l_{21}}}=2$$, $$v_{R_{r_{21}}}=3$$ and $$v_{R_{o_{21}}}=3$$ are in row $$id_1=v_{R_{l_{21}}}\times 2^{2}+v_{R_{r_{21}}}=11$$ of sub-lookup table $$T_{21}$$. This is true.

 For $$j=2$$, $$v_{R_{l_{22}}}=0$$, $$v_{R_{r_{22}}}=0$$ and $$v_{R_{o_{22}}}=0$$ are in row $$id_2=v_{R_{l_{22}}}\times 2^{2}+v_{R_{r_{22}}}=0$$ of sub-lookup table $$T_{22}$$. This is true.


5. $$\pi_2==\sum_{j=1}^{2} 2^{2(j-1)} \pi_{10+j}$$ where

$$\pi_2=3$$
and
$$\sum_{j=1}^{2} 2^{2(j-1)} \pi_{10+j}= \pi_{11}+2^2 \pi_{12}=3+4\times 0=3$$

This equality is true.

Therefore, output of this phase is $$1$$.