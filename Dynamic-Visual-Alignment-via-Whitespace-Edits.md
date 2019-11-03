```racket
  #:with for/*mat-columns (format-id #'*mat  "for/~a-columns" #'*mat)
  #:with for*/*mat-columns (format-id #'*mat "for*/~a-columns" #'*mat)
```

vs

```racket
  #:with  for/*mat-columns (format-id #'*mat  "for/~a-columns" #'*mat)
  #:with for*/*mat-columns (format-id #'*mat "for*/~a-columns" #'*mat)
```

My routine:

1. Inject aligning whitespace to "open up" the code and align structural elements
  - syntactic patterns that reflect semantic patterns
  - e.g., above: `#:with` keywords, `/*mat-columns` suffix, parens around expression, ...
  - align columns of related syntax left or right
  - "weighted minimal edit distance" heuristic
2. Edit the code
3. Re-normalize whitespace to "pack up" the code for "storage."

<<whitespace-routine.gif>>

This should be automated. It was pretty common with Perl in the '90s.