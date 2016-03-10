Discussion [here](http://notat.io/viewtopic.php?f=5&t=118) and [here](http://lilypond.1069038.n5.nabble.com/Variable-slur-thickness-td188374.html)

The default look of slurs in lilypond is not ideal, because their thickness is constant. Short slurs will have the same thickness (in the middle) as very long slurs, which leads to either short slurs that are too thick or long slurs that are too thin.

The following code adjust the thickness of each slur in proportion to its length:

```lilypond
#(define (variable-slur-thickness min-l max-l min-t max-t) (lambda (grob)
  (let* ((cpt (ly:grob-property grob 'control-points))
        (cp0 (car cpt)) (cp3 (cadddr cpt))
        (x0 (car cp0)) (y0 (cdr cp0))
        (x1 (car cp3)) (y1 (cdr cp3))
        (len (sqrt (+ (expt (- x1 x0)  2) (expt (- y1 y0)  2))))
        (thickness
          (if (> len max-l)
            max-t
            (if (< len min-l)
              min-t
              (+ min-t (* (- len min-l) (/ (- max-t min-t) (- max-l min-l)))))
        
        (ly:grob-set-property! grob 'thickness thickness))))

\layout {
  \override Slur.after-line-breaking = #(variable-slur-thickness 3 10 1.4 2.7)
}

```