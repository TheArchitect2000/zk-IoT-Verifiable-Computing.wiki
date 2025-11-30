Setup($$3$$, $$4$$, $$4$$, $$2$$, $$2$$, $$7$$, $$3$$): This function outputs $$6$$ sub-lookup tables, proving key $$pk$$ and verifying key $$vk$$, that are calculated as following:  

Consider program with $$4$$ lines. 

Assume, $$w=4$$ and $$c=2$$. Therefore, have $$2$$ equal sub-lookup tables $$T_{j1}$$ and $$T_{j2}$$ with $$2^4=16$$ rows for instruction with $$id_{instruction}=j$$ and $$2$$-bits inputs. 

Assume, $$id_{and}=1$$, $$id_{or}=2$$, $$id_{xor}=3$$, $$id_{add}=4$$, $$id_{sub}=5$$. Therefore, have

$$T_{11}=T_{12}=\begin{pmatrix} 0 & 0 & 0 & 0 & 0 & 0\\ 
0 & 0 & 0 & 1 & 0 & 0\\
 0&0&1&0&0&0\\
 0&0&1&1&0&0\\
 0&1&0&0&0&0\\
 0&1&0&1&0&1\\ 
0&1&1&0&0&0\\
 0&1&1&1&0&1 \\
1&0&0&0&0&0\\
1&0&0&1&0&0\\
1&0&1&0&1&0\\
1&0&1&1&1&0\\
1&1&0&0&0&0\\
1&1&0&1&0&1\\
1&1&1&0&1&0\\
1&1&1&1&1&1
\end{pmatrix}$$

and

$$T_{21}=T_{22}=\begin{pmatrix} 
0 & 0 & 0 & 0 & 0 & 0\\ 
0 & 0 & 0 & 1 & 0 & 1\\
 0&0&1&0&1&0\\
 0&0&1&1&1&1\\
 0&1&0&0&0&1\\
 0&1&0&1&0&1\\ 
0&1&1&0&1&1\\
 0&1&1&1&1&1 \\
1&0&0&0&1&0\\
1&0&0&1&1&1\\
1&0&1&0&1&0\\
1&0&1&1&1&1\\
1&1&0&0&1&1\\
1&1&0&1&1&1\\
1&1&1&0&1&1\\
1&1&1&1&1&1
\end{pmatrix}$$

and

$$T_{31}=T_{32}=\begin{pmatrix} 
0 & 0 & 0 & 0 & 0 & 0\\ 
0 & 0 & 0 & 1 & 0 & 1\\
 0&0&1&0&1&0\\
 0&0&1&1&1&1\\
 0&1&0&0&0&1\\
 0&1&0&1&0&0\\ 
0&1&1&0&1&1\\
 0&1&1&1&1&0 \\
1&0&0&0&1&0\\
1&0&0&1&1&1\\
1&0&1&0&0&0\\
1&0&1&1&0&1\\
1&1&0&0&1&1\\
1&1&0&1&1&0\\
1&1&1&0&0&1\\
1&1&1&1&0&0
\end{pmatrix}$$


$$T_{51}=T_{52}=\begin{pmatrix}
0&0&0&0&0&0&0&0\\
0&0&0&0&1&1&1&1\\
0&0&0&1&0&1&1&1\\
0&0&0&1&1&1&0&1\\
0&0&1&0&0&1&0&1\\
0&0&1&0&1&0&1&1\\
0&0&1&1&0&0&1&1\\
0&0&1&1&1&0&0&1\\
0&1&0&0&0&0&1&0\\
0&1&0&0&1&0&0&0\\
0&1&0&1&0&0&0&0\\
0&1&0&1&1&1&1&1\\
0&1&1&0&0&1&1&1\\
0&1&1&0&1&1&0&1\\
0&1&1&1&0&1&0&1\\
0&1&1&1&1&0&1&1\\
1&0&0&0&0&1&0&0\\
1&0&0&0&1&0&1&0\\
1&0&0&1&0&0&1&0\\
1&0&0&1&1&0&0&0\\
1&0&1&0&0&0&0&0\\
1&0&1&0&1&1&1&1\\
1&0&1&1&0&1&1&1\\
1&0&1&1&1&1&0&1\\
1&1&0&0&0&1&1&0\\
1&1&0&0&1&1&0&0\\
1&1&0&1&0&1&0&0\\
1&1&0&1&1&0&1&0\\
1&1&1&0&0&0&1&0\\
1&1&1&0&1&0&0&0\\
1&1&1&1&0&0&0&0\\
1&1&1&1&1&1&1&1\\
\end{pmatrix}$$


In $$T_{11}$$, $$T_{21}$$ and $$T_{31}$$, the first two columns are for the left input, the second two columns are for the right input, and the last two columns are for the output. In $$T_{51}$$, the first two columns are for the left input, the second two columns are for the right input, the fifth column is for $$borrow_{in}$$, the sixth and seventh columns are for output and the last column is for $$borrow_{out}$$. In instruction "sub", $$output=left\hspace{1mm}input-right\hspace{1mm}input-borrow_{in}$$.

Here, $$s=4$$. Assume, $$p=7$$ and $$g=3$$ is a generator of $$\mathbb{F}_p=\mathbb{F}_7$$. Also, assume $$\tau=2$$ a random number of $$\mathbb{F}_7$$. Therefore, $$pk=(g,g\tau,g\tau^2,g\tau^3,g\tau^4)=(3,6,5,3,6)$$ and $$vk=(g,g\tau)=(3,6)$$ are proving key and verifying key for KZG polynomial commitment schema.