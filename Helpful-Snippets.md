This collection contains small snippets picked up in the gitter chat / stackoverflow and twitter.

### Compile settings for packageBin

Question

> Is it possible to use a custom compiler setting when packaging with universal:packageBin? When I run universal:packageBin I would like to first compile with -Xdisable-assertions before packaging so that I can use assertions more liberally during production and testing. Is this possible?

Solution

```scala
commands += Command("betterPackage") { state: State => 
   "clean" :: "set scalacOption in Compile += \"-Xdisable-assertions\"" :: 
   "universal:packageBin" :: "session clear" :: state 
}
```