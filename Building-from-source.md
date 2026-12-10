Use JDK 21. 

```bash
./gradlew build
```

Does what it says on the tin, and runs the tests and writes the jar to `build/libs/`. `./gradlew assemble` builds the jar without running the tests.

 One of the tests, `packTest`, reads two real packs and is skipped unless you pass them:

```bash
./gradlew build -Pchimera.pack.complementary=<zip> -Pchimera.pack.bsl=<zip>
```

`packTest` runs only if you give it [Complementary Reimagined](https://modrinth.com/shader/complementary-reimagined) r5.10.1 and [BSL](https://modrinth.com/shader/bsl-shaders) v10.1.9 (happens to just be the two packs I tested the most). The rest of the test set is listed in [`testpacks/corpus/pins`](https://github.com/shayangohar/chimera-shaders/tree/main/testpacks/corpus/pins), with Modrinth download links and hashes. The pack zips aren't in the repository since a lot of them are ARR.
