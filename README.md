ckormanyos/phase_portraits
==================

`ckormanyos/phase_portraits` creates beautiful color phase portraits of complex functions.

A series of computer-algebra notebooks are used to create vivid, colorful phase portraits of
selected functions in the complex plane. The seminal book on this topic (see [1]) describes
how to make phase portraits.

The full selection of phase portraits can be found in the [images/gallery](./images/gallery)
folder. Each image is represented in a colorful $2048{\times}2048$ pixel PNG.

## Examples

An example is shown below in `basic_flat_sin_one_over_z_no_axes.png`.
Here we observe the phase portrait of the function

$$
f(z)=\sin\left(\dfrac{1}{z}\right){\text{,}}
$$

with no axes or grid of any kind, for $z=x+iy$, with $-9/16{\le}x{\le}9/16$ and $-9/16{\le}y{\le}9/16$.

![](./images/gallery/basic_flat_sin_one_over_z_no_axes.png)

A second example presents _layered_ _rings_, as visualized via the function

$$
f(z)=\dfrac{(z^6-1)(z^6-(4/10) ^6)}{(z^6+1)(z^6+(4/10)^6)}{\text{,}}
$$

again without axes or grid, for $z=x+iy$, with $-6/5{\le}x{\le}6/5$ and $-6/5{\le}y{\le}6/5$.

![](./images/gallery/basic_flat_layered_rings_pow6_no_axes.png)

## References

[1] E. Wegert, _Visual_ _Complex_ _Functions:_ _An_ _Introduction_ _with_ _Phase_ _Portraits_
(Birkhaeuser/Springer New York, 2012)
