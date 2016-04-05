Converting a normal single-page PDF into a PDF of two-sided double spreads, to be printed on a duplex printer, then folded and bound:

- Install [pdfjam](http://www2.warwick.ac.uk/fac/sci/statistics/staff/academic-research/firth/software/pdfjam)
- Create the following script named `booklet` and put it in `/usr/local/bin` or other directory on the path:

  ```bash
  #!/usr/bin/env bash
  
  pdfjam --quiet --a3paper --landscape --suffix booklet --signature '20' \
    --preamble '\usepackage{everyshi} \makeatletter \EveryShipout{\ifodd\c@page\pdfpageattr{/Rotate 180}\fi} \makeatother' -- "$@"
  ```

  (the `signature` option determines the number of pages per signature. This number should be a multiple of 4.)

  Then make it executable:

  ```bash
  $ chmod +x /usr/local/bin/booklet
  ```

- Run the script on any PDF you wish to turn into a booklet:

  ```bash
  $ booklet myfile.pdf
  ```