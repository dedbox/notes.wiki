Micro-DSLs are small programming languages specialized to the development of a particular application. Micro-DSLs are more specialized than DSLs which cover a whole application domain.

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

A function and a macro

```racket
(define (info msg . args)
  (when verbose? (displayln (format "info: ~a" (apply format msg args)))))

(define config (new gl-config%))

(define-syntax-rule (send-config/info name expr)
  (let ([val expr]) (info "~a ~a" 'name val) (send config name val)))

(send-config/info set-double-buffered #t)
(send-config/info set-depth-size      24)
(send-config/info set-stencil-size     0)
(send-config/info set-multisample-size 0)
```

# The Costs And Benefits of Meta-Programming

Two kinds of macros:

- code generation
- code analysis

# Safe and Easy Program Transformations
