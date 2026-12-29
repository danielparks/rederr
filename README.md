# rederr — Run a program and make stderr red

```
$ rederr my-program
. . .
```

Put rederr options before the executable name. All arguments after the
executable name are passed unchanged to the child process.

If output is emitted on both stderr and stdout at near the same time it may end
up out of order. Unfortunately, I don’t see a good way to fix this.

## License

Unless otherwise noted, this project is dual-licensed under the Apache 2 and MIT
licenses. You may choose to use either.

 * [Apache License, Version 2.0](LICENSE-APACHE)
 * [MIT license](LICENSE-MIT)

### Contributions

Unless you explicitly state otherwise, any contribution you submit as defined
in the Apache 2.0 license shall be dual licensed as above, without any
additional terms or conditions.
