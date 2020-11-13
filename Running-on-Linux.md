1. Make sure you have Docker installed. See <https://docs.docker.com/engine/install/> for instructions.
2. Open a terminal
3. Run the following:

```
docker pull captn3m0/cosmere-books
docker run --rm --volume "$(pwd):/output" captn3m0/cosmere-books:latest [book-code]
```

[bookname] is optional. See https://github.com/captn3m0/cosmere-books/#generation for list of book codes.

The generate books will be present in your current working directory. Books are generated in EPUB/MOBI/PDF/CBZ formats as applicable.