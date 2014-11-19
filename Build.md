# Build

```
./regen.py
./gradlew installApp
```

TODO: fold the code generation into a gradle task.

You will now have the parser in:

    build/install/svparse/bin

Run a test like this:

    ./build/install/svparse/bin/svparse regressiontests/simple/project.xml

Or like this:

    ./runtest.py regressiontests/simple

To run all tests:

    ./runtests.py
