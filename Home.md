Welcome to the LazyMat wiki!

This contains the backlog refinement plans for this project.

Features to work on
- [ ] Proxy class for late binding and deferred execution: this should cast to matrix type
- [ ] Vector and Scalar interoperability
- [ ] UnaryExpr factory
- [x] support vectorized operations
- [x] matrix types and template specialization
- [ ] efficient constructor injection for `std::array`, `std::vector`, and `std::initializer_list<std::initializer_list>` types
  - Avoid temporaries
  - Add proper static assertions and implement fail-first
- [x] support for large array objects (beyond 256x256)
  - [x] resolve stack and heap overflow

---
Testing: 
- [x] Neg
- [x] Log
- [x] Log10
- [x] Log2
- [x] Exp
- [x] Exp2
- [x] Sqrt
- [x] Cbrt
- [x] Sin
- [x] Cos
- [x] Tan
- [ ] Asin
- [ ] ACos
- [ ] ATan
- [ ] Sinh
- [ ] Cosh
- [ ] Tanh
- [ ] ASinh
- [ ] ACosh
- [ ] ATanh
- [ ] Erf
- [ ] Erfc
- [ ] TGamma
- [ ] LGamma
- [ ] Ceil
- [ ] Floor
