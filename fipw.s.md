# Overview

A 16-bits integer that is viewed as fixed point number, with a 12 bits integer part an a 4 bits decimal part.

As such, a _fipw_ has a signed value between _-2048_ (`$8000`) and _2047+15/16_ (`$7fff`).

The fipw will use [saturation arithmetic](https://en.wikipedia.org/wiki/Saturation_arithmetic).

# Operations

* addition : `fipw_add`
* substraction : `fipw_sub`
* multiplication : `fipw_mul` ; the intermediate result is a 24+8 bits fixed point value, first converted to 28+4 bits by arithmetical shift to the right, then applying saturation.
* division : `fipw_div` ; the left operand is converted to a 24+8 bits fixed point value by arithmetic shift to the left, then applying saturation.
* to integer : `fipw_to_int` ; the value is converted by arithmetic shift to the right.
* from integer : `fipw_from_int` ; the value is converted by arithmetic shift to the left.