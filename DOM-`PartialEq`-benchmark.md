## Setup

| | |
|---|---|
| **CPU** | Intel Core Ultra 9 185H |
| **OS** | Windows build 26100.4061 |
| **Benchmark** | `dom_partial_eq` (`components/script_bindings/benches/dom_partial_eq.rs`) |
| **How to Run** | `cargo bench -p servo-script-bindings` |

## Results in #46722

As of https://github.com/servo/servo/pull/46722

| Benchmark | Lower bound | Estimate | Upper bound |
|---|---|---|---|
| `ptr_eq_same` | 598.35 ps | 602.22 ps | 606.18 ps |
| `ptr_eq_different` | 615.17 ps | 619.21 ps | 623.09 ps |
| `dom_eq_same` | 514.00 ps | 519.76 ps | 525.78 ps |
| `dom_eq_different` | 514.45 ps | 520.22 ps | 526.39 ps |

## Conclusion

The current reflector comparison (`dom_eq_*`) is consistently **~100 ps faster** than `std::ptr::eq` (`ptr_eq_*`), which is counter-intuitive — `std::ptr::eq` is a single stdlib call, while the current impl routes through multiple non-`#[inline]` cross-crate calls (`DomObject::reflector` → `Reflector::reflector` → `Reflector::PartialEq`): https://github.com/servo/servo/blob/6954c43b82bad26a2c210bd64832dc040dcc7f3b/components/dom_struct/domobject.rs#L75-L78
