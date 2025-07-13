Welcome to the gpu-comp wiki!

### Entropy and Cross-Entropy Derivation in `create_entropy_model` (`mock-data-old-adapted.ipynb`)
Here is a derivation of the entropy calculation of `create_entropy_model` in `mock-data-old-adapted.ipynb` with probability $p_i = \frac{c_i}{S}$, where $c_i$ are the discrete counts and $S$ is the normalizing sum.

$$H(p) = -\sum_i p_i \log p_i = -\sum_i \frac{c_i}{S} \log \frac{c_i}{S} = -\sum_i \frac{c_i}{S} (\log c_i-\log S)= -\sum_i \frac{c_i}{S} \log c_i+ \sum_i\frac{c_i}{S} \log S = \log S -\frac{1}{S}\sum_i c_i \log c_i $$

Quantizing the probabilites to $q_i$ with a precision of $\mathcal{P}$ means for the quantized counts pmf $c'_i=q_i 2^\mathcal{P}$, that $\sum_i c'_i = 2^\mathcal{P}$. Therefore the cross-entropy is:

$$H(p,q) = -\sum p_i \log q_i = -\sum_i \frac{c_i}{S} \log \frac{c'_i}{2^\mathcal{P}} =  \sum_i \frac{c_i}{S} \log \frac{2^\mathcal{P}}{c'_i} =  \sum_i \frac{c_i}{S}( \mathcal{P}- \log{c'_i}) =  \mathcal{P} - \frac{1}{S}\left(\sum_i c_i \log c'_i\right)$$


