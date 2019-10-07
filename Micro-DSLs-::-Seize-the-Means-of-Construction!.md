A *micro-DSL* is a macro or small set of macros bound within a restricted scope. Micro-DSLs offer many of the benefits of meta-programming, but for a fraction of the cost. Thinking about macros as small, local program transformations is a safe and easy way to start meta-programming.

# Meta-programming Is Hard... Until It Isn't

The learning curve seems steep at first. Once the underlying principles become clear, the learning curve evaporates. Hence, we ought to strive understand those core principles as quickly possible.

# What Is a Micro-DSL?

A local macro
 
```racket
(define-syntax-rule (define-colors [name R G B] ...)
  (define-values (name ...) (values (list R G B) ...)))

(define-colors
  ;;       R G B
  [black   0 0 0]
  [red     1 0 0]
  [green   0 1 0]
  [blue    0 0 1]
  [cyan    0 1 1]
  [magenta 1 0 1]
  [yellow  1 1 0]
  [white   1 1 1])
```

```racket
> red
'(1 0 0)
> blue
'(0 0 1)
```

A small set of macros

# The Costs And Benefits of Meta-Programming

# Safe and Easy Program Transformations
