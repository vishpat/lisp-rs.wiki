# Syntax

## Variables
```Scheme
(define x 1)
(define y 1.0)
(define city "Chapel Hill")
```

## If Expression

```Scheme
(if (> x 10) 1 2)
(if (!= x y) (sqr x) (cube y))
```

## Lambda Expression

```Scheme
(define sqr (lambda (x) (* x x)))
(sqr 20)

(define area-of-circle 
   (lambda (r) (* pi (sqr r))))

(area-of-cirle 10.0)
```


