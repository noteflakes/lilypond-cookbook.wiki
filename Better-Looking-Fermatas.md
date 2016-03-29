The stock fermatas are placed too close to notes. To solve this:

```lilypond
fermata = #(let ((m (make-articulation "fermata")))
  (set! (ly:music-property m 'tweaks)
    (acons 'padding 1 (ly:music-property m 'tweaks)))
  m)
```