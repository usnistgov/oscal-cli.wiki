## How to set up java for local building and testing:

1. Go to https://adoptium.net/temurin/releases/ and get JDK version 11 LTS for your operating system
2. Once installed, run `/usr/libexec/java_home -V` to see the path to the installed JDK. You may have other JDKs installed. Copy the path listed for temurin 11 JDK.
3. Create/edit the file `~/.m2/toolchains.xml` and add the below. This tells Maven where the temurin 11 JDK is located, which is used to build the `oscal-cli`, `liboscal-java`, and `metaschema-java` projects. For additional information, see: https://maven.apache.org/guides/mini/guide-using-toolchains.html

```
<?xml version="1.0" encoding="UTF-8"?>
<toolchains>
  <!-- JDK toolchains -->
  <toolchain>
    <type>jdk</type>
    <provides>
      <version>11</version>
      <vendor>temurin</vendor>
    </provides>
    <configuration>
      <jdkHome>INSERT PATH HERE</jdkHome>
    </configuration>
  </toolchain>
</toolchains>
```

## Switching between java installations
The build instructions `pom.xml` of `oscal-cli` specify Temurin 11, but you may have additional java installations.
To see what you have installed, run `/usr/libexec/java_home -V`

Run `java -version` to see your active java installation. Take note of the version number.

You can set a command line alias to switch your active java installation between version 11 and your current active java version.

### Mac/Linux

Open your shell's configuration file
```bash
vim ~/.bashrc
```

```zsh
vim ~/.zshrc
```
Add an alias for version 11 and your current active java version.
```bash
alias j11="export JAVA_HOME=`/usr/libexec/java_home -v 11.0.26`; java -version"
```
```bash
alias jxx="export JAVA_HOME=`/usr/libexec/java_home -v <version>`; java -version"
```

Reload shell configuration to apply changes.
```bash
source ~/.bashrc
```

```zsh
source ~/.zshrc
```

Use the alias to switch back and forth between java versions.
```bash
> j11
openjdk version "11.0.26" 2025-01-21
OpenJDK Runtime Environment Temurin-11.0.26+4 (build 11.0.26+4)
OpenJDK 64-Bit Server VM Temurin-11.0.26+4 (build 11.0.26+4, mixed mode)
```

## Local building and testing
`oscal-cli` depends on `liboscal-java` and `metaschema-java`

`git clone` all three repositories

```shell
git clone https://github.com/usnistgov/metaschema-java.git
```

```shell
git clone https://github.com/usnistgov/liboscal-java.git
```

```shell
git clone https://github.com/usnistgov/oscal-cli.git
```


Run `mvn install` in `metaschema-java`, `liboscal-java`, `oscal-cli` repositories in that order.
This installs each project in its repository and also installs each project locally in `~/.m2/repository/gov/nist/secauto`. Each installed version is contained in a separate folder.

You can run the oscal-cli executable:
```bash
cd target/cli-core-VERSION-oscal-cli/bin
./oscal-cli -version
```

By running `oscal-cli -version`, you can see these dependencies.
```shell
> oscal-cli -version

oscal-cli 1.0.3 built at 2025-03-12 13:50 from branch main (5cfe61c) at https://github.com/usnistgov/oscal-cli.git
liboscal-java v3.0.3 built at 2025-03-11 20:54 from branch main (f2ca876) at https://github.com/usnistgov/liboscal-java.git
oscal v1.1.2 built at 2025-03-11 20:54 from branch 4f02dac6f698efda387cc5f55bc99581eaf494b6 (4f02dac) at https://github.com/usnistgov/OSCAL.git
metaschema-java 0.12.2 built at 2023-09-19T20:12:43+0000 from branch f50c0658054175fd2d72fb8755404e8a998e0fb3 (f50c065) at https://github.com/usnistgov/metaschema-java
metaschema v0.9.0 built at 2023-09-19T20:12:43+0000 from branch a36f579e1e30abb2263895242cdbd2cf4bd29513 (a36f579) at https://github.com/usnistgov/metaschema

```

## Build a new/prototype version of `liboscal-java` , to update its OSCAL version

1. Set the OSCAL submodule in `liboscal-java` to a tag/commit hash
```bash
cd oscal/
git checkout <commit id> # commit hash, if prototype branch
git checkout v1.2.2 # tag, if release
```

2. Change `<version>` in `pom.xml` of `liboscal-java`. This step prevents the install of your prototype version from overwriting your currently installed version.

Example of change:

Original
```xml
<version>3.0.3</version>
```

New
```xml
<version>3.1.0</version>
```

3. Rebuild `liboscal-java`
```bash
# return to root directory of liboscal-java repository before building
mvn install
```

4. Rebuild `oscal-cli` to use your prototype `liboscal-java`. Go to `pom.xml` of `oscal-cli` and change the following line to use the prototype version
```xml
<dependency.liboscal-java.version>3.1.0</dependency.liboscal-java.version>
```

5. Change `<version>` in `pom.xml` of `oscal-cli`. This step prevents the install of your prototype version from overwriting your currently installed version.

Example of change:

Original
```xml
<version>1.0.3</version>
```

New
```xml
<version>1.1.0</version>
```

Note: make sure `dependency.log4j2.version` in both pom.xml files have matching versions

6. Rebuild `oscal-cli`
```bash
# return to root directory of oscal-cli repository before building
mvn install -o # -o offline mode, to limit build to only local repositories
```

### Extended command, build while preventing reformatting changes

```bash
mvn clean install -o -Dformatter.skip=true -Dlicense.skip=true # to prevent reformatting changes from cluttering git history
```


