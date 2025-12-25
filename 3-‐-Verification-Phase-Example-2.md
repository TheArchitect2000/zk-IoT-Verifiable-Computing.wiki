Verify($$\mathbb{F_p}$$, $$Com=(Com_0,Com_1)=(9,9)$$, $$\pi$$): This function outputs $$1$$ if
1. $$e(Com_0-[\pi_3]_1,[1]_1)== e(\pi_4,[x-g^3]_1)$$, 


where

$$e(Com_0-[\pi_3]_1,[1]_1)=e(9-[9]_1,[1]_1)=e(9-9pk(0),pk(0))$$

$$\hspace{7cm}=e(16,3)=e(11\times 3, 1\times 3)=11\times 1 e(3,3)=11e(3,3)$$ 

and

$$e(\pi_4,[x-g^3]_1)=e(6,pk(1)-g^3pk(0))=e(6,8)=e(2 \times 3,14 \times 3)=2 \times 14e(3,3)=11e(3,3)$$. 

Therefore, this equality is true.

2. $$e(Com_1-[\pi_5]_1,[1]_1)==e(\pi_6,[x-g^3]_1)$$, where

$$e(Com_1-[\pi_5]_1,[1]_1)=e(9-5pk(0),pk(0))=e(11,3)=e(15 \times 3, 1\times 3)=15\times 1e(3,3)=15e(3,3)$$

and

$$e(\pi_6,[x-g^3]_1)=e(2,pk(1)-10pk(0))=e(2,8)=e(12 \times 3,14\times 3)=12\times 14e(3,3)=15e(3,3)$$.

Therefore, this equality is true.

3. $$e(\pi_1-[\pi_7+...+\pi_{16}]_1,[1]_1)==e(\pi_17,[x-g^3]_1)$$, where

$$e(\pi_1-[\pi_7+...+\pi_{16}]_1,[1]_1)=e(14-[7]_1,[1]_1)=e(14-7pk(0),pk(0))=e(10,3)=e(9\times 3, 1\times 3)=9\times 1e(3,3)=9e(3,3)$$

and

$$e(\pi_{17},[x-g^3]_1)=e(8,pk(1)-10pk(0))=e(8,8)=e(14\times 3,14\times 3)=14\times 14e(3,3)=9e(3,3)$$.


4. $$v_{R_{l_{rj}}}$$, $$v_{R_{r_{rj}}}$$, $$v_{R_{o_{rj}}}$$, $$carry_{in_j}$$, $$carry_{out_j}$$, $$borrow_{in_j}$$ and $$borrow_{out_j}$$ are in row $$id_j=v_{R_{l_{rj}}}\times 2^{\frac{w}{c}+1}+v_{R_{r_{rj}}}+borrow_{in_j}$$ of sub-lookup table $$T_{id_{instruction_{rj}}}$$ for $$j=1,2,..,c$$.

For $$j=1$$, $$v_{R_{l_{31}}}=\pi_7=2$$, $$v_{R_{r_{31}}}=\pi_9=0$$, $$v_{R_{o_{31}}}=\pi_{11}=2$$, $$carry_{in_1}=$$, $$carry_{out_j}$$, $$borrow_{in_j}$$ and $$borrow_{out_j}$$ are in row $$id_j=v_{R_{l_{rj}}}\times 2^{\frac{w}{c}+1}+v_{R_{r_{rj}}}+borrow_{in_j}$$ of sub-lookup table $$T_{id_{instruction_{rj}}}$$ for $$j=1,2,..,c$$.


5. $$\pi_2==\sum_{j=1}^{c} 2^{\frac{w}{c}(j-1)} \pi_{2c+6+j}$$


