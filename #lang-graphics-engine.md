### Printing a Shader

```racket
#lang graphics-engine

(define-shader vertex-shader
  (#%version 330 core)
  (layout ([location 0]) in vec4 vPosition)
  (layout ([location 1]) in vec4 vColor)
  (out vec4 color)
  (uniform mat4 mvp)
  (define (main) : void
    (set! gl_Position (* mvp vPosition))
    (set! color vColor)))

(display (shader-string vertex-shader))
(exit)
```