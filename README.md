# Envision-Lang

Envision scripting language implemented in Java.

## Build from source

Use JDK 21 and Maven 3.9. The build depends on `whodundid:EUtil:3.0.0-SNAPSHOT`.
Install the same public EUtil revision used by CI before building Envision-Lang.
Run these commands from the Envision-Lang checkout with a free sibling directory named EUtil-build.

```sh
git clone https://github.com/placeholderdev7/EUtil.git ../EUtil-build
git -C ../EUtil-build checkout --detach 87e900638c4a57823dd73c1f8c13e2f22832ac8e
mvn -f ../EUtil-build/pom.xml clean install
mvn clean verify
```

The resulting library is `target/Envision-Lang-0.0.7-SNAPSHOT.jar`.
