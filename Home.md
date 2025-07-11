Welcome to the gpu-comp wiki!

Here is a derivation of the entropy calculation of `create_entropy_model` in `mock-data-old-adapted.ipynb` with probability $p_i = \frac{c_i}{S}$, where $c_i$ is the integer number of occurances and $S$ the normalizing sum.

$$H(p) = -\sum_i p_i \log p_i = -\sum_i \frac{c_i}{S} \log \frac{c_i}{S} = -\sum_i \frac{c_i}{S} (\log c_i-\log S)= -\sum_i \frac{c_i}{S} \log c_i+ \sum_i\frac{c_i}{S} \log S = \log S -\frac{1}{S}\sum_i c_i \log c_i $$

and here the cross-entropy:
