# Octan

*an intro to an octal world*

Build the book locally:

```bash
make         # → letter + 6×9 trade
make pdf     # → build/octan.pdf       (letter)
make trade   # → build/octan-trade.pdf (6×9)
```

On each push to `main`, GitHub Actions builds both PDFs and publishes them to GitHub Pages:

- Site: https://atppp.github.io/octan/
- Letter PDF: https://atppp.github.io/octan/octan.pdf
- Trade PDF (6×9): https://atppp.github.io/octan/octan-trade.pdf
