## Area of a Circle

```Scheme
(define pi 314)
(define r 10)
(define sqr (lambda (r) (* r r)))
(define area (lambda (r) (* pi (sqr r))))
(area r)
```

## Max of 3

```Scheme
(define my-max3 
   (lambda  (x y z)
     (if (& (> x y) (> x z))
       x
       (if (> y z) 
            y
            z))))

(my-max3 1 8 3)  
```

## Adder

```Scheme
(define add-n 
   (lambda (n) 
      (lambda (a) (+ n a))))

(define add-5 (add-n 5))

(add-5 10)
```

## Fibonacci numbers using tail recursion
```Scheme
(define fib
  (lambda (n a b) 
     (if (= n 0) a 
        (if (= n 1) b 
           (fib (- n 1) b (+ a b))))))
                  
(fib 10 0 1)
```


## Factorial using tail recursion
```Scheme
(define fact 
  (lambda (n a) 
    (if (= n 1) a 
      (fact (- n 1) (* n a)))))
                        
(fact 10 1)
```

