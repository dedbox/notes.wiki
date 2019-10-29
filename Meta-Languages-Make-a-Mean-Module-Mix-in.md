# The Idea

Write a small `#lang` shim to augment or bootstrap into another `#lang`.

Ex:
```racket
#lang glm/swizzle racket/base

(define v (vec 1 2 3))

v.yzzx.wxy
```

`glm/swizzle` is a "meta-language." It enables the `read-cdot` parameter, so reading the identifier `v.yzzx.wxy` produces the s-expression `(#%dot (#%dot v yzzx) wxy)`. It also injects `(require glm glm/swizzle)` into a sub-module containing the rest of the file with `racket/base` as its module-path.

```racket
(define-syntax-parser swizzle-dot
  [(dot a:expr b:swizzle-id) #'(swizzle a b)]
  [(dot a b:id)
   (define a* (local-expand #'a 'expression null))
   (if (identifier? a*)
       (format-id #'dot "~a.~a" a* #'b)
       (raise-syntax-error #f "invalid swizzle" this-syntax))])
```

# The Technique

To avoid scoping issues, inject the statement that imports the `#%dot` macro into the body of the module being read.

```racket
  (define (swizzle-read port)
    (parameterize ([read-cdot #t])
      `(module ,(gensym 'swizzle) ,(read port)
         (require glm glm/swizzle)
         ,@(port->list read port))))
```

Putting it all together:

```racket
;;; glm/swizzle.rkt

#lang racket/base

(require syntax/parse/define
         (for-syntax racket/base))

(provide (rename-out [swizzle-dot #%dot])

(define-syntax-parser swizzle-dot
  [(dot a:expr b:swizzle-id) #'(swizzle a b)]
  [(dot a b:id)
   (define a* (local-expand #'a 'expression null))
   (if (identifier? a*)
       (format-id #'dot "~a.~a" a* #'b)
       (raise-syntax-error #f "invalid swizzle" this-syntax))])

(module reader racket/base
  (require racket/port)

  (provide (rename-out
            [swizzle-read read]
            [swizzle-read-syntax read-syntax]))

  (define (swizzle-read port)
    (parameterize ([read-cdot #t])
      `(module ,(gensym 'swizzle) ,(read port)
         (require glm glm/swizzle)
         ,@(port->list read port))))

  (define (swizzle-read-syntax path port)
    (datum->syntax #f (swizzle-read port))))
```