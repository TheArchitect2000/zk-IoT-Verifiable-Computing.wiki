# For logical instruction "and"
$$Verify(\mathbb{F}, vk=6, \Pi_{Look\hspace{1mm}up}=(Com_{Look\hspace{1mm}up},\pi_{Look\hspace{1mm}up})=((4,0,0,0,0,0,0,0,0),(2,2,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0)))$$:&#x20;

1- The Verifier checks $`c=8`$ values sent $`\pi_{Look\hspace{1mm}up}^{i+1}=y_i=E_i(r)`$, for $`i=1,2,..,8`$ by KZG polynomial commitment scheme as following:\
&#x20;    \
$`e(\pi_{Look\hspace{1mm}up}^{9+i},vk-gr)=e(Com_{Look\hspace{1mm}up}^i-g\pi_{Look\hspace{1mm}up}^{i+1},g)`$\
&#x20;    \
For $`i=1`$, have\
$`e(\pi_{Look\hspace{1mm}up}^{10},vk-gr)=e(Com_{Look\hspace{1mm}up}^1-g\pi_{Look\hspace{1mm}up}^{2},g)`$

where $`e(\pi_{Look\hspace{1mm}up}^{10},vk-gr)=e(0,6-2)=e(0,4)=e(0\times g,2\times g)=0\times e(g,g)=0`$ and 

$`e(Com_{Look\hspace{1mm}up}^1-g\pi_{Look\hspace{1mm}up}^{2},g)=e(4-(2\times 2),2)=e(0,2)=e(0\times g, g)=0\times e(g,g)=0`$ 

For $`i=2,...,8`$, have\
$`e(\pi_{Look\hspace{1mm}up}^{9+i},vk-gr)=e(0,6-2)=e(0,4)=e(0\times g,2\times g)=0\times e(g,g)=0`$ and 

$`e(Com_{Look\hspace{1mm}up}^i-g\pi_{Look\hspace{1mm}up}^{i+1},g)=e(0-(2\times 0),2)=e(0,2)=e(0\times g, g)=0\times e(g,g)=0`$ 

2- The Verifier calculates $`d=\sum_{i=1}^{8}2^{4(i-1)}\pi_{Look\hspace{1mm}up}^{i+1}`$ and checks
$`d=\pi_{Look\hspace{1mm}up}^{1}`$.

Here, have $`d=\sum_{i=1}^{8}2^{4(i-1)}\pi_{Look\hspace{1mm}up}^{i+1}= \pi_{Look\hspace{1mm}up}^1+2^4 \pi_{Look\hspace{1mm}up}^2+2^8 \pi_{Look\hspace{1mm}up}^3+...+2^{28}\pi_{Look\hspace{1mm}up}^9=2+0+0+...+0=2`$

and $`\pi_{Look\hspace{1mm}up}^{1}=2`$. Therefore, $`d=\pi_{Look\hspace{1mm}up}^{1}`$.