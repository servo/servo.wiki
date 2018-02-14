# Simplify the 2d canvas rendering implementation

**Background information**: The HTML specification defines a `<canvas>` element that can use a 2d or 3d rendering context. Servo's implementation contains several inefficiencies that make some websites perform slowly or run out of memory when performing complex canvas operations. The goal of this project is to make these websites perform better when loaded in Servo.

**Tracking issue**: https://github.com/servo/servo/issues/14627 (please ask questions here)

**Initial steps**:
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe to it first!) introducing your group and asking any necessary questions 

**Subsequent steps**:
