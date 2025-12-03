Setup($$3$$, $$4$$, $$4$$, $$2$$, $$2$$, $$7$$, $$3$$): This function outputs $$6$$ sub-lookup tables, proving key $$pk$$ and verifying key $$vk$$, that are calculated as following:  

Consider program with $$4$$ lines. 

Assume, $$w=4$$ and $$c=2$$. Therefore, have $$2$$ equal sub-lookup tables $$T_{j1}$$ and $$T_{j2}$$ with $$2^4=16$$ rows for logical instructions and $$2^5=32$$ rows for mathematical instructions with $$id_{instruction}=j$$ and $$2$$-bits inputs. 

Assume, $$id_{and}=1$$, $$id_{or}=2$$, $$id_{xor}=3$$, $$id_{add}=4$$, $$id_{sub}=5$$, $$id_{mul}=6$$, $$id_{div}=7$$. Therefore, have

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

,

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

,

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

,


$$T_{41}=T_{42}=\begin{pmatrix} 
0&0&0&0&0&0&0&0\\
0&0&0&0&1&0&1&0\\
0&0&0&1&0&0&1&0\\
0&0&0&1&1&1&0&0\\
0&0&1&0&0&1&0&0\\
0&0&1&0&1&1&1&0\\
0&0&1&1&0&1&1&0\\
0&0&1&1&1&0&0&1\\
0&1&0&0&0&0&1&0\\
0&1&0&0&1&1&0&0\\
0&1&0&1&0&1&0&0\\
0&1&0&1&1&1&1&0\\
0&1&1&0&0&1&1&0\\
0&1&1&0&1&0&0&1\\
0&1&1&1&0&0&0&1\\
0&1&1&1&1&0&1&1\\
1&0&0&0&0&1&0&0\\
1&0&0&0&1&1&1&0\\
1&0&0&1&0&1&1&0\\
1&0&0&1&1&0&0&1\\
1&0&1&0&0&0&0&1\\
1&0&1&0&1&0&1&1\\
1&0&1&1&0&0&1&1\\
1&0&1&1&1&1&0&1\\
1&1&0&0&0&1&1&0\\
1&1&0&0&1&0&0&1\\
1&1&0&1&0&0&0&1\\
1&1&0&1&1&0&1&1\\
1&1&1&0&0&0&1&1\\
1&1&1&0&1&1&0&1\\
1&1&1&1&0&1&0&1\\
1&1&1&1&1&1&1&1\\
\end{pmatrix}$$


,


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


, 


$$T_{61}=T_{62}=\begin{pmatrix}
\end{pmatrix}$$


and


$$T_{71}=T_{72}=\begin{pmatrix}
\end{pmatrix}$$


For logical instructions "and", "or" and "xor", in sub-lookup tables, $$T_{11}$$, $$T_{21}$$ and $$T_{31}$$, the first two columns are for the left input, the second two columns are for the right input, and the last two columns are for the output. 

For mathematical instruction "add", in sub-lookup table $$T_{41}$$, the first two columns are for the left input, the second two columns are for the right input, the fifth column is for $$carry_{in}$$, the sixth and seventh columns are for output and the last column is for $$carry_{out}$$. In this sub-lookup table, $$output=left\hspace{1mm}input+right\hspace{1mm}input+carry_{in}$$.

For mathematical instruction "sub", in sub-lookup table $$T_{51}$$, the first two columns are for the left input, the second two columns are for the right input, the fifth column is for $$borrow_{in}$$, the sixth and seventh columns are for output and the last column is for $$borrow_{out}$$. In this sub-lookup table, $$output=left\hspace{1mm}input-right\hspace{1mm}input-borrow_{in}$$.

Here, $$s=4$$. Assume, $$p=17$$ and $$g=3$$ is a generator of $$\mathbb{F}_p=\mathbb{F}_7$$. Also, assume $$\tau=7$$ a random number of $$\mathbb{F}_7$$. Therefore, $$pk=(g,g\tau,g\tau^2,g\tau^3,g\tau^4)=(3,4,11,9,12)$$ and $$vk=(g,g\tau)=(3,4)$$ are proving key and verifying key for KZG polynomial commitment schema.

Here, $$s=4$$. Assume, $$p=17$$ and $$g=3$$ is a generator of $$\mathbb{F}_p$$= $$\mathbb{F}_7$$. Also, assume $$\tau=7$$ a random number of $$F_{17}$$. Therefore, $$pk=(g,g\tau,g\tau^2,g\tau^3,g\tau^4)=(3,4,11,9,12)$$ and $$vk=(g,g\tau)=(3,4)$$ are proving key and verifying key for KZG polynomial commitment schema.