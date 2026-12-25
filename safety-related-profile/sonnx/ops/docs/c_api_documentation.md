# C API documentation

This document describes the C implementation of the following operators and explains how it relates to their informal specifications: [QuantizeLinear (float, uint8)](./quantize_linear.md) and [Conv (float)](./conv2.md).

# Contents

1. [Common data structures and conventions](#1-common-data-structures-and-conventions)
2. [`ctensor_quantize_linear`](#2-ctensor_quantize_linear)
3. [`cconv`](#3-cconv)


---

# 1. Common data structures and conventions

## 1.1 Tensor structures

A tensor is a small struct holding its rank, its dimensions and a pointer to its elements. There is one struct per element type, all with the same layout:

| C struct | Header | Element type (`t_data`) | Spec type |
|----------|--------|-------------------------|-----------|
| `struct ctensor` | `ctensor.h` | `float *` | float tensor |
| `struct ctensor_ui8` | `ctensoruint8.h` | `uint8_t *` | uint8 tensor |
| `struct ctensor_i32` | `ctensorint32.h` | `int32_t *` | int32 tensor |
| `struct ctensor_i8` | `ctensorint8.h` | `int8_t *` | int8 tensor |

| Field | Type | Meaning |
|-------|------|---------|
| `t_rank` | `int32_t` | Number of dimensions $n$. A rank of `0` denotes a scalar tensor (one element). |
| `t_dims` | `int32_t *` | Array of `t_rank` dimension sizes. |
| `t_data` | element pointer | Elements stored contiguously in row-major order. The number of elements is the product of the dimensions (`cdim_size`). |

For `Concat`, which takes a variable number of input tensors, the header `ctensorconcat.h` also defines a list type:

```c
typedef struct { int32_t count; struct ctensor *items; } ctensors;
```

`count` is the number of tensors $N$ and `items` points to an array of `count` tensors, owned by the caller.

## 1.2 Creating and releasing tensors

| Function | Purpose |
|----------|---------|
| `cdim_create_1(n)`, `cdim_create_2(p, q)` | Allocate a dimension array for a rank-1 or rank-2 tensor. Returns `NULL` if the allocation fails. |
| `ctensor_create(ds, n)`, `ctensor_create_ui8(ds, n)`, `ctensor_create_i32(ds, n)`, `ctensor_create_i8(ds, n)` | Allocate the data buffer for a tensor of dimensions `ds` and rank `n`. The elements are **not initialized**. |
| `ctensor_clear*`, `ctensor_reset*` | Set all elements to zero, or to a given value. |

---

# 2. `ctensor_quantize_linear`

Specification: [QuantizeLinear (float, float, uint8)](./quantize_linear.md#float-uint8).
Header: `ctensorquantizelinear.h`.

## 2.1 Signature

```c
void ctensor_quantize_linear(struct ctensor x, float scale,
                             uint8_t zero_point, struct ctensor_ui8 r);
```

## 2.2 Description

Quantizes the float tensor `x` into the uint8 tensor `r`: for every element,

$$
r[i] = \text{clip}\big(\text{roundTiesToEven}(x[i] /_{f32} scale) + zero\_point,\ 0,\ 255\big)
$$

with saturation into $[0, 255]$ and NaN mapped to `0`.

## 2.3 Parameters

| Parameter | Type | Direction | Specification name | Description |
|-----------|------|-----------|--------------------|-------------|
| `x` | `struct ctensor` | in | $X$ | Float tensor to quantize. Any f32 value is accepted (finite, $\pm 0$, subnormal, $\pm\text{inf}$, NaN). |
| `scale` | `float` | in | $y\_scale$ | Scale of the quantization. **Shall be non-zero.** |
| `zero_point` | `uint8_t` | in | $y\_zero\_point$ | Zero point of the quantization. |
| `r` | `struct ctensor_ui8` | out | $Y$ | Result tensor, allocated by the caller, with the same shape as `x`. |

The attributes `axis`, `block_size`, `output_dtype`, `precision` and `saturate` of the specification do not appear in the signature: they are restricted to a single value (restrictions R1 to R5), so the function implements exactly that case (per-tensor quantization to uint8, float32 division).

## 2.4 Preconditions

| Id | Precondition | Origin in the specification |
|----|--------------|-----------------------------|
| P1 | `x` and `r` have the same shape (same dimensions); in particular `x.t_data` holds at least `cdim_size(r.t_dims, r.t_rank)` elements. | `E_QUANTIZELINEAR_UINT8_CONSTR_X_0010` |
| P2 | `scale != 0` (neither `+0.0` nor `-0.0`). | `E_QUANTIZELINEAR_UINT8_CONSTR_YSCALE_0010` |
| P3 | `x.t_data` and `r.t_data` point to valid buffers (creation succeeded). | General |

## 2.5 Behavior

For each flat index `i` of `r` (all elements are processed independently):

1. `v / scale` is computed as a `float` division.
2. `rintf` rounds the quotient to an integral float using the current rounding mode (round to nearest, ties to even).
3. The zero point (converted to a number) is added. The sum is computed in `double`; its result is the same as the f32 addition of the specification, because the sum is exact whenever the rounded quotient is at most $2^{24}$ in absolute value, and is otherwise far outside $[0, 255]$.
4. The value is clipped with `fmin(255.0, fmax(0.0, ...))`. `fmax(0.0, NaN)` returns `0.0`, which implements the NaN-to-zero rule.
5. The clipped value is converted to `uint8_t`.

## 2.7 Traceability: C elements and specification elements

| C element | Equivalent in the specification |
|-----------|---------------------------------|
| `struct ctensor x` | Input $X$, float tensor. Its shape is constrained by `E_QUANTIZELINEAR_UINT8_CONSTR_X_0010` (same shape as $Y$). |
| `x.t_data[i]`, `v = x.t_data[i]` | $X[i]$, the element of $X$ at [tensor index](./../common/definitions.md#tensor_index) $i$ (flat, row-major index). |
| `float scale` | $y\_scale$, float scalar. Precondition `E_QUANTIZELINEAR_UINT8_CONSTR_YSCALE_0010` ($y\_scale \neq 0$). |
| `uint8_t zero_point`, `wz = (int32_t) zero_point` | $y\_zero\_point$, uint8 scalar (`wz` is its value used as a number in the sum). |
| `struct ctensor_ui8 r` | Output $Y$, uint8 tensor. `r.t_dims` and `r.t_rank` give its shape (`E_QUANTIZELINEAR_UINT8_CONSTR_Y_0010`); `r.t_data[i]` is $Y[i]$. |
| Return type `void` | "Stores the result in $Y$". The only error condition of the specification ($y\_scale = 0$) is a precondition. |
| (no parameter) | Attributes `axis`, `block_size`, `output_dtype`, `precision`, `saturate`: fixed by restrictions R1 to R5. |
| `m = cdim_size(r.t_dims, r.t_rank)` | Number of tensor indices $i$ of $Y$ ("for any tensor index $i$"). |
| Loop `for (i = 0; ; ++i)` | Tensor index $i$ of the definition $Y[i] = \ldots$. |
| `o = m - 1`, `if (0 <= o)`, `if (i == o) break;` | No counterpart (loop bounds, empty tensor). |
| `v / scale` | $X[i] /_{f32} y\_scale$ (IEEE 754 float division). |
| `rintf(...)` | $\text{roundTiesToEven}(\cdot)$. |
| `(double) rintf(...) + (double) wz` | $T[i] = \text{roundTiesToEven}\big(X[i] /_{f32} y\_scale\big) +_{f32} y\_zero\_point$, the unclipped quantized value. (The sum is made in `double`; the clipped result is the same, see 2.5.) |
| `fmax(0.0, ...)`, `fmin(255.0, ...)` | $\text{clip}(v, lo, hi) = \min(\max(v, lo), hi)$ with $lo = 0$ and $hi = 255$ (range of uint8). For a NaN, `fmax` returns `0.0`: this is the case "$Y[i] = 0$ if $X[i]$ is NaN". When $T[i] = +\text{inf}$ or $-\text{inf}$ (an infinite $X[i]$), the clipping gives $255$ or $0$: these are the cases "$X[i] = +\text{inf}$" and "$X[i] = -\text{inf}$" of the case definition (for a positive $y\_scale$). |
| `c` | $\text{clip}(T[i], 0, 255)$: the value of $Y[i]$ in the three finite cases of the case definition ($0$, $255$, $\text{uint8}(T[i])$). |
| `(uint8_t) c`, `r.t_data[i] = ...` | $Y[i]$. Guarantees `E_QUANTIZELINEAR_UINT8_CONSTR_Y_0020` ($0 \le Y[i] \le 255$). |

---

# 3. `cconv`

Specification: [Conv](./conv2.md), for 2 spatial axes, `NOTSET` padding, with the bias $B$.
Header: `copconv2d.h`.

## 3.1 Signature

```c
int cconv(struct ctensor x, struct ctensor w, struct ctensor b,
          struct ctensor r, int32_t str_h, int32_t str_w, int32_t dil_h,
          int32_t dil_w, int32_t pad_top, int32_t pad_left,
          int32_t pad_bottom, int32_t pad_right);
```

## 3.2 Description

Computes the standard 2D convolution of the float tensor `x` with the kernel `w`, adds the bias `b`, and stores the result in `r`: for every output index $(b, c, m, n)$,

$$
r[b, c, m, n] = \sum_{i=0}^{dW_1-1} \sum_{j=0}^{dW_2-1} \sum_{z=0}^{dW_3-1}
X_p[b,\ i,\ m \cdot str\_h + j \cdot dil\_h,\ n \cdot str\_w + z \cdot dil\_w] \cdot w[c, i, j, z]
\ +\ b[c]
$$

where $X_p$ is `x` padded with zeros (`pad_top`, `pad_left`, `pad_bottom`, `pad_right`). This is the formula of the specification, with the dilated kernel $W_d$ expressed as `dil_h`, `dil_w`, and with the broadcast bias $B_b[c]$ expressed as the bias value $b[c]$ of the output channel $c$ .

## 3.3 Parameters

| Parameter | Type | Direction | Specification name | Description |
|-----------|------|-----------|--------------------|-------------|
| `x` | `struct ctensor` | in | $X$ | Input tensor, shape $(dX_0, dX_1, dX_2, dX_3)$ = (batch, channels, height, width). |
| `w` | `struct ctensor` | in | $W$ | Kernel, shape $(dW_0, dW_1, dW_2, dW_3)$ = (output channels, input channels, kernel height, kernel width). |
| `b` | `struct ctensor` | in | $B$ | Bias, rank 1, shape $(dB_0)$ with $dB_0 = dW_0$: one value per output channel. |
| `r` | `struct ctensor` | out | $Y$ | Result tensor, allocated by the caller, shape $(dY_0, dY_1, dY_2, dY_3)$. Fully overwritten on success. |
| `str_h`, `str_w` | `int32_t` | in | `strides[0]`, `strides[1]` | Stride along the height and along the width. |
| `dil_h`, `dil_w` | `int32_t` | in | `dilations[0]`, `dilations[1]` | Dilation along the height and along the width. |
| `pad_top`, `pad_left` | `int32_t` | in | `pads[0]`, `pads[1]` | Number of zero rows added above and zero columns added to the left of `x`. |
| `pad_bottom`, `pad_right` | `int32_t` | in | `pads[2]`, `pads[3]` | Number of zero rows added below and zero columns added to the right of `x`. |

The bias $B$ is a mandatory argument (a null or empty tensor is not handled). To compute a convolution **without** bias, pass a bias tensor of $dW_0$ elements filled with `0.0` (for example `ctensor_create` followed by `ctensor_clear`).
The attributes `auto_pad`, `group` and `kernel_shape` are not parameters: `auto_pad` is restricted to `NOTSET` (R2), `kernel_shape` is given by the shape of `w`, and `group` is implicitly `1`.

## 3.4 Preconditions

| Id | Precondition | Origin in the specification |
|----|--------------|-----------------------------|
| P1 | `x`, `w` and `r` have rank 4, `b` has rank 1, and `t_data` of each of the four points to a valid buffer. | `E_CONV_REAL_CONSTR_X_0010` (2 spatial axes) |
| P2 | $dX_1 = dW_1$ (the kernel has as many input channels as `x`; i.e. `group = 1`). | `E_CONV_REAL_CONSTR_X_0020` with $group = 1$ |
| P3 | $dY_0 = dX_0$ and $dY_1 = dW_0$. If $dY_1 > dW_0$ the kernel is read out of bounds. | `E_CONV_REAL_CONSTR_STRIDES_0020` and following |
| P4 | $dY_2 = \left\lfloor \dfrac{dX_2 + pad\_top + pad\_bottom - (dil\_h \cdot (dW_2 - 1) + 1)}{str\_h} \right\rfloor + 1$, and the same for the width with `pad_left`, `pad_right`, `str_w`, `dil_w`, $dX_3$, $dW_3$. | `E_CONV_REAL_CONSTR_STRIDES_0020` |
| P5 | `str_h`, `str_w`, `dil_h`, `dil_w` are strictly positive. | `E_CONV_REAL_CONSTR_STRIDES_0010`, `E_CONV_REAL_CONSTR_DILATIONS_0010` |
| P6 | `pad_top`, `pad_left`, `pad_bottom`, `pad_right` are non-negative. | `E_CONV_REAL_CONSTR_PADS_0010` |
| P7 | The bias has one value per output channel: $dB_0 = dW_0$ (and therefore $dB_0 = dY_1$). If $dB_0 < dY_1$ the bias is read out of bounds. | `E_CONV_REAL_CONSTR_B_0010`, `E_CONV_FLOAT_CONSTR_B_0010` (shape), `E_CONV_FLOAT_CONSTR_B_0020` (same type as `x`: float) |

## 3.5 Behavior

For each output element $(b, c, m, n)$, `cconv` calls `w_channels_calculate_conv_conv`, which accumulates in `float`:

1. for each input channel $i$ in $[0, dW_1)$, `w_lines_calculate_conv` sums over the kernel rows $j \in [0, dW_2)$ and `w_cools_calculate_conv` sums over the kernel columns $z \in [0, dW_3)$ (so the kernel sizes are `w.t_dims[2]` and `w.t_dims[3]`);
2. the input coordinate of a tap is $(b, i, \ m \cdot str\_h + j \cdot dil\_h - pad\_top, \ n \cdot str\_w + z \cdot dil\_w - pad\_left)$ in `x`;
3. if this coordinate is outside `x` (negative or beyond the dimensions) the tap reads the padding value `0.0`; otherwise it reads `x`;
4. the tap contributes `x_val * w_val` to the running sum;
5. once the sum over all input channels, kernel rows and kernel columns is complete, `cconv` reads the bias value `b.t_data[c]` of the output channel $c$ and stores `sum + b[c]` (a `float` addition) in `r`.

## 3.6 Return value and errors

`1` if all output elements were computed, `0` if a coordinate buffer (for `r` or for `b`) could not be allocated (the output is then only partially computed).


## 3.7 Traceability: C elements and specification elements

**Names.** The specification uses $b, c, m, n$ for the indices of an element of $Y$ and $i, j, z$ for the three summation indices. The C code uses other letters, which differ between the main function and the helpers (and `n`, `m` are even used for the batch and the channel in the helpers). Note also that in `cconv` the parameter `b` is the **bias tensor**, not the batch index:

| Specification | `cconv` | `w_channels_calculate_conv` | `w_lines_calculate_conv` | `w_cools_calculate_conv` | `coords_from_x_p_conv` |
|---------------|---------|------------------------|---------------------|---------------------|-------------------|
| batch $b$ | `nn` | `n` | `n` | `n` | `b` (`x_p_coords[0]`) |
| output channel $c$ | `mm` | `m` | `m` | `m` | not used |
| output row $m$ | `y_hh` | `y_h` | `y_h` | `y_h` | not used |
| output column $n$ | `y_ww` | `y_w` | `y_w` | `y_w` | not used |
| input channel $i$ (sum over $[0, dW_1-1]$) | not used | `cc` | `c` | `c` | `c` (`x_p_coords[1]`) |
| kernel row $j$ (sum over $[0, dW_2-1]$) | not used | not used | `ii` | `i` | not used |
| kernel column $z$ (sum over $[0, dW_3-1]$) | not used | not used | not used | `jj` | not used |

**`cconv`** (main function):

| C element | Equivalent in the specification |
|-----------|---------------------------------|
| `struct ctensor x` | Input $X$, shape $(dX_0, dX_1, dX_2, dX_3)$; rank 4 by `E_CONV_REAL_CONSTR_X_0010` (R1). |
| `struct ctensor w` | Kernel $W$, shape $(dW_0, dW_1, dW_2, dW_3)$. |
| `struct ctensor b` | Bias $B$, shape $(dB_0)$ with $dB_0 = dW_0$ (`E_CONV_REAL_CONSTR_B_0010`, `E_CONV_FLOAT_CONSTR_B_0010`, `E_CONV_FLOAT_CONSTR_B_0020`). |
| `struct ctensor r` | Output $Y$, shape $(dY_0, dY_1, dY_2, dY_3)$. `r.t_data[r_coords]` is $Y[b,c,m,n]$. |
| `str_h`, `str_w` | `strides[0]`, `strides[1]` (`E_CONV_REAL_CONSTR_STRIDES_0010`: strictly positive). |
| `dil_h`, `dil_w` | `dilations[0]`, `dilations[1]` (`E_CONV_REAL_CONSTR_DILATIONS_0010`), which define the dilated kernel $W_d$. |
| `pad_top`, `pad_left` | `pads[0]`, `pads[1]`: number of elements added at the beginning of the two spatial axes by $\text{pad}(X, pads)$ (`E_CONV_REAL_CONSTR_PADS_0010`: non-negative). |
| `pad_bottom`, `pad_right` | `pads[2]`, `pads[3]`: number of elements added at the end of the two spatial axes. Not read by the code: they act only through the shape of $Y$ (`E_CONV_REAL_CONSTR_STRIDES_0020`). |
| (no parameter) | `group` (implicitly 1); `auto_pad` (R2); `kernel_shape` (given by `w.t_dims[2]`, `w.t_dims[3]`). |
| Return type `int` | No counterpart: `1` = computed, `0` = allocation failure (of `r_coords_array` or `b_coords_array`). The specification has no error condition for real numbers. |
| `n = r.t_dims[0]`, `m = r.t_dims[1]`, `y_h = r.t_dims[2]`, `y_w = r.t_dims[3]` | $dY_0$ (batch size), $dY_1$ (number of output channels), $dY_2$ and $dY_3$ (sizes of the output for the two spatial axes). |
| Loops `nn`, `mm`, `y_hh`, `y_ww` (bounds `o`, `o1`, `o2`, `o3`) | $b \in [0, dY_0-1]$, $c \in [0, dY_1-1]$, $m \in [0, dY_2-1]$, $n \in [0, dY_3-1]$. |
| `r_coords_array` and `r_coords = coffset(...)` | The tensor index $(b, c, m, n)$ of $Y$ and its flat offset. |
| `b_coords_array[0] = mm` | The index $c$ in $B$ (a rank-1 tensor): the bias of the output channel $c$. It is set once per output channel, outside the loops over the spatial positions. |
| `b_coords = coffset(b_coords_array, b.t_dims, b.t_rank)` | The flat offset of $B[c]$ in `b.t_data`. |
| `b_val = b.t_data[b_coords]` | $B_b[b, c, m, n] = B[c]$: the value of the broadcast bias $B_b = \text{broadcast}(B, (dY_0, dY_1, dY_2, dY_3))$ at this output position (the same value for every batch index and spatial position). |
| `w_channels_calculate_conv(...)`, `value` | The triple sum $\sum_i \sum_j \sum_z (\ldots)$ for this $(b, c, m, n)$ (without the bias term). |
| `r.t_data[r_coords] = value + b_val` | $Y[b, c, m, n] = \sum_i \sum_j \sum_z (\ldots) + B_b[c]$: the sum and the bias, added with the IEEE 754 `float` addition (`E_CONV_FLOAT_FUNC_0010`). |
| `flag`, `malloc` of `r_coords_array` and `b_coords_array` | No counterpart (status, memory). |

**`w_channels_calculate_conv`**:

| C element | Equivalent in the specification |
|-----------|---------------------------------|
| `x`, `w`, `str_*`, `dil_*`, `pad_*` | The same objects as in `cconv`. |
| `n`, `m`, `y_h`, `y_w` | The indices $b$, $c$, $m$, $n$ of the output element (see the table of names). |
| `c = w.t_dims[1]` | $dW_1$, the number of feature maps of $W$ (equal to $dX_1$ when $group = 1$, `E_CONV_REAL_CONSTR_X_0020`). |
| Loop `cc` from `0` to `o = c - 1` | The outermost summation index $i$ in $\sum_{i=0}^{dW_1-1}$. |
| `w_lines_calculate_conv(..., cc, ...)`, `value` | The inner double sum $\sum_j \sum_z (\ldots)$ for this $i$. |
| `sum = sum + value`, `sum` initialised to `0.0` | The summation over $i$ (IEEE 754 float additions, `E_CONV_FLOAT_FUNC_0010`). |
| `flag`, `aux_flag` | No counterpart (allocation status). |

**`w_lines_calculate_conv`**:

| C element | Equivalent in the specification |
|-----------|---------------------------------|
| `c` (parameter) | The input channel $i$. |
| `i = w.t_dims[2]` | $dW_2$, size of the first spatial axis of the kernel. |
| Loop `ii` from `0` to `o = i - 1` | The summation index $j$ in $\sum_{j=0}^{dW_2-1}$. |
| `w_cools_calculate_conv(..., ii, ...)`, `value`, `sum = sum + value` | The sum over $z$ for this $(i, j)$, then the summation over $j$. |

**`w_cools_calculate_conv`**:

| C element | Equivalent in the specification |
|-----------|---------------------------------|
| `c` (parameter) | The input channel $i$. |
| `i` (parameter) | The kernel row $j$ (not the channel). |
| `cols = w.t_dims[3]` | $dW_3$, size of the second spatial axis of the kernel. |
| Loop `jj` from `0` to `o = cols - 1` | The summation index $z$ in $\sum_{z=0}^{dW_3-1}$. |
| `x_h = y_h * str_h + i * dil_h` | The first spatial index of $X_p$: $m \cdot strides[0] + j \cdot dilations[0]$. Multiplying the kernel index by the dilation is how $W_d = \text{dilation}(W, dilations)$ is applied (the inserted zeros are never visited). |
| `x_w = y_w * str_w + jj * dil_w` | The second spatial index of $X_p$: $n \cdot strides[1] + z \cdot dilations[1]$. |
| `x_coords_array` $= (n, c, x\_h, x\_w)$ | The tensor index $(b, i, \cdot, \cdot)$ in the padded tensor $X_p$. |
| `coords_from_x_p_conv(x, x_coords_array, pad_top, pad_left)`, `x_val` | $X_p[b, i, m \cdot strides[0] + j \cdot dilations[0], n \cdot strides[1] + z \cdot dilations[1]]$. |
| `w_coords_array` $= (m, c, i, jj)$, `coffset(...)` | The tensor index $(c, i, j, z)$ of $W$ and its flat offset. |
| `w_val = w.t_data[w_coords]` | $W_d[c, i, j, z]$ (the non-zero entries of the dilated kernel are the entries of $W$). |
| `x_val * w_val` | The product $X_p[\ldots] \cdot W_d[c, i, j, z]$. |
| `sum = sum + x_val * w_val`, `sum` initialised to `0.0` | The summation over $z$ of the products. |
| `flag`, `aux_flag`, `malloc` of the two arrays | No counterpart. |

**`coords_from_x_p_conv`**:

| C element | Equivalent in the specification |
|-----------|---------------------------------|
| `x_p_coords` | A tensor index of the padded tensor $X_p = \text{pad}(X, pads)$. |
| `pad_top`, `pad_left` | `pads[0]`, `pads[1]`. |
| `n = x_p_coords[2] - pad_top`, `m = x_p_coords[3] - pad_left` | The coordinates in $X$ of the element of $X_p$ (padding shifts the origin by `pads[0]` and `pads[1]`). |
| `coffset(x_coords_array, x.t_dims, x.t_rank) >= 0` | The test "this index belongs to $X$" (`coffset` returns `-1` outside the dimensions). |
| `x.t_data[x_coords]` | $X_p[\ldots] = X[b, c, n, m]$ for an index inside $X$. |
| `0.0` returned otherwise | The padding value of $\text{pad}$: "The padding value is 0" (attribute `pads`). |
| Returned structure (`__field_0`, `__field_1`) | The value $X_p[\ldots]$, and an allocation status (no counterpart). |

## 4.10 Other values of `auto_pad` (preprocessing)

The restriction R2 fixes `auto_pad` to `NOTSET`: the caller gives the padding explicitly (`pad_top`, `pad_left`, `pad_bottom`, `pad_right`) and `cconv` has no `auto_pad` parameter. The other values of the ONNX attribute (`VALID`, `SAME_UPPER`, `SAME_LOWER`) define the padding implicitly. They can be supported by a **preprocessing step** that runs before `cconv`, converts them into explicit pads, and computes the dimensions needed to allocate `r`. The same step is valid for `cconvinteger`  and `c_maxpool`.

**Notation.** For each spatial axis $i$ ($i = 0$: height, $i = 1$: width):

| Symbol | Meaning | Source |
|--------|---------|--------|
| $D_i$ | Size of the input along the axis | `x.t_dims[2 + i]` ($dX_{2+i}$) |
| $k_i$ | Size of the kernel along the axis | `w.t_dims[2 + i]` ($dW_{2+i}$), i.e. `kernel_shape[i]` |
| $s_i$ | Stride | `str_h` ($i=0$), `str_w` ($i=1$) |
| $d_i$ | Dilation | `dil_h`, `dil_w` |
| $K_i = d_i \cdot (k_i - 1) + 1$ | Extent of the dilated kernel | computed |
| $p_i^{b}$, $p_i^{e}$ | Padding at the beginning and at the end of the axis | `pad_top`, `pad_bottom` ($i=0$); `pad_left`, `pad_right` ($i=1$) |
| $O_i$ | Size of the output along the axis | `r.t_dims[2 + i]` ($dY_{2+i}$) |

This is the order of the attribute `pads` of the specification: $(x1\_begin, x2\_begin, x1\_end, x2\_end) = (p_0^b, p_1^b, p_0^e, p_1^e)$ = (`pad_top`, `pad_left`, `pad_bottom`, `pad_right`).

**Computation of the padding.** With $P_i = p_i^b + p_i^e$ the total padding of the axis:

| `auto_pad` | $P_i$ | $p_i^{b}$ | $p_i^{e}$ | $O_i$ |
|------------|-------|-----------|-----------|-------|
| `NOTSET` | as given | as given | as given | $\left\lfloor \dfrac{D_i + P_i - K_i}{s_i} \right\rfloor + 1$ |
| `VALID` | $0$ | $0$ | $0$ | $\left\lfloor \dfrac{D_i - K_i}{s_i} \right\rfloor + 1$ (requires $D_i \ge K_i$) |
| `SAME_UPPER` | $\max\big(0,\ (O_i - 1) \cdot s_i + K_i - D_i\big)$ | $\lfloor P_i / 2 \rfloor$ | $P_i - \lfloor P_i / 2 \rfloor$ | $\left\lceil D_i / s_i \right\rceil$ |
| `SAME_LOWER` | same as `SAME_UPPER` | $P_i - \lfloor P_i / 2 \rfloor$ | $\lfloor P_i / 2 \rfloor$ | $\left\lceil D_i / s_i \right\rceil$ |

In the two `SAME` modes the output size does not depend on the kernel, and the total padding is shared between the two sides as equally as possible. When $P_i$ is odd, the extra element is added at the end for `SAME_UPPER` and at the beginning for `SAME_LOWER`. The formula of $O_i$ is the same as the output-size constraint `E_CONV_REAL_CONSTR_STRIDES_0020` (precondition P4), applied to the computed pads; after the preprocessing, preconditions P4 and P6 of 4.4 hold by construction.

**C implementation of the preprocessing.**

```c
#include <stdint.h>

typedef enum { AUTO_PAD_NOTSET, AUTO_PAD_VALID,
               AUTO_PAD_SAME_UPPER, AUTO_PAD_SAME_LOWER } auto_pad_t;

/* One spatial axis.
   in         : size of the input along the axis   (D)
   k          : size of the kernel along the axis  (kernel_shape[i])
   stride, dil: strides[i], dilations[i]
   pad_begin, pad_end : output for VALID, SAME_UPPER and SAME_LOWER;
                        used as given (input) for NOTSET
   returns    : size of the output along the axis (O).
                Requires in + pad_begin + pad_end >= dil * (k - 1) + 1. */
static int32_t auto_pad_axis(auto_pad_t mode, int32_t in, int32_t k,
                             int32_t stride, int32_t dil,
                             int32_t *pad_begin, int32_t *pad_end) {
  int32_t ke = dil * (k - 1) + 1;                    /* K: dilated kernel extent */
  if (mode == AUTO_PAD_VALID) {
    *pad_begin = 0;
    *pad_end = 0;
  } else if (mode == AUTO_PAD_SAME_UPPER || mode == AUTO_PAD_SAME_LOWER) {
    int32_t out = (in + stride - 1) / stride;        /* ceil(D / s) */
    int32_t total = (out - 1) * stride + ke - in;    /* P */
    if (total < 0) total = 0;
    int32_t small = total / 2, large = total - small;
    *pad_begin = (mode == AUTO_PAD_SAME_UPPER) ? small : large;
    *pad_end   = (mode == AUTO_PAD_SAME_UPPER) ? large : small;
  }                                                   /* NOTSET: pads as given */
  return (in + *pad_begin + *pad_end - ke) / stride + 1;   /* floor: numerator >= 0 */
}
```

**Use before `cconv`.**
