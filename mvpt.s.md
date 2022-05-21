# Overview

A basic structure and operation to model the position of a moving object in a 2D space.

# Structure

The coordinates of the immediate position of the point will be noted (`x`,`y`) with the x-axis pointing to the right, and the y-axis pointing to the bottom.

The coordinates of the speed vector of the point will be noted (`dx`, `dy`).

```asm
                rsreset
mvpt_x          rs.w    1 ; fixed point word
mvpt_y          rs.w    1 ; fixed point word
mvpt_dx         rs.w    1 ; fixed point word
mvpt_dy         rs.w    1 ; fixed point word
SIZEOF_mvpt     rs.w    0 ; 
```

# Operations

* `mvpt_tick` : apply the speed vector to the position, i.e. `x += dx` and `y += dy`