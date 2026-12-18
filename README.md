# BigIntegers_Java

A Java learning repository containing two separate decimal-integer implementations. The code stores decimal digits as text or byte arrays and demonstrates addition, subtraction, and (in the signed implementation) comparison without using `java.math.BigInteger` for the arithmetic.

## Requirements

- JDK 8 or newer. The included NetBeans project targets Java 8 (`javac.source=1.8`, `javac.target=1.8`).
- No third-party runtime dependencies are declared.

## Project layout

```text
src/
  biginteger/
    BigInteger.java   # String-backed, non-negative arithmetic example
    BigIntegers.java  # Byte-array-backed signed arithmetic implementation
    Main.java         # Console example for biginteger.BigInteger
  ...                 # Additional independent examples/implementations
build.xml             # NetBeans-generated Ant build
nbproject/            # NetBeans project configuration
```

## Implementations

### `biginteger.BigInteger`

This class stores the value as a decimal `String` and provides:

- `BigInteger(int)` and `BigInteger(String)` constructors.
- `add(BigInteger)`, which returns a new instance containing the sum.
- `subtract(BigInteger)`, which returns a new instance containing the difference.

The implementation is intended for non-negative decimal digit strings. It does not provide a complete signed-integer contract; in particular, subtraction assumes the result is non-negative.

Example (the same class used by `Main`):

```java
BigInteger a = new BigInteger("12345678910111213141516");
BigInteger b = new BigInteger("16151413121110987654321");
System.out.println(a.add(b));
```

Compile and run this example from the repository root:

```bash
mkdir -p out
javac -d out src/biginteger/BigInteger.java src/biginteger/Main.java
java -cp out biginteger.Main
```

### `biginteger.BigIntegers`

This is a separate implementation backed by a `byte[]`. It exposes `Add`, `Sub`, and `compareTo` operations and tracks a sign. The mutating `Add` and `Sub` methods update the receiver rather than returning a new value.

The current parser is permissive: it skips characters that are not decimal digits instead of rejecting the entire input. Treat this class as an educational implementation, not as a validated arbitrary-precision arithmetic library.

## Build

The repository includes a NetBeans-generated Ant project. You can compile the configured project with:

```bash
ant clean jar
```

The checked-in NetBeans configuration currently names `biginteger.BigInteger` as the application main class, but that class has no `main` method. Use the explicit `javac` / `java` example above to run the demonstrated console program.

## Tests and limitations

- No maintained automated test suite is currently present.
- The repository contains several independent implementations and exercises; they are not a single interchangeable API.
- The string-backed `BigInteger` class is not a drop-in replacement for `java.math.BigInteger`.
- The signed `BigIntegers` parser and arithmetic require further validation before production use.

## License

This project is distributed under the GNU General Public License v3.0. See [LICENSE](LICENSE).
