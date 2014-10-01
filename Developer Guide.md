This should provide some information on how to contribute, develop and do stuff around `sbt-native-packager`.

## Testing

Most (all?) tests in sbt-native-packager use the `scripted` library. This will fork a new instance of sbt and load a project, running commands specified in the `test` file.

For most ubuntu systems, you can run a "as much as possible" run via:

    $ sbt
    >  scripted universal/* debian/* rpm/*

The "native" tests are split by operating system, and then descriptive-ish name for what the test does.   Current categories of tests:

* `osx` - Tests creating dmg files - `scripted osx/*`
* `windows` - Requires WiX 3.6 installation, testing creating MSIs - `scripted windows/`
* `cygwin` - Requires cygwin installed in the default location.  Tests generated BASH files in cygwin (pathing fun)
* `debian` - Requires `dpkg`, tests constructing debian files - `scripted debian/*`
* `rpm` - Requires rpmbuild, tests constructing rpm files - `scripted rpm/*`
* `universal` - Requires `zip`, `tar` and `xz`.  Tests generating OS-generic files, although it will use some OS native commands as these generally cause less issues than Java counterparts - `scripted universal/*`

You can run a specific test via the command `scripted <test-group>/<test-type>`.

## Documentation

The documentation can be found under [src/sphinx](https://github.com/sbt/sbt-native-packager/tree/master/src/sphinx).

### Build the docs

First you have to install the `sphinx` and necessary dependencies

```bash
sudo apt-get install python-sphinx  python-pip
sudo pip install sphinx_bootstrap_theme
```

Now start up sbt with `sbt` and start the automatic compilation with

```bash
~sphinx:generateHtml
```

Open the `index.html` at `target/sphinx/html`.

* [reStructuredText documentation](http://sphinx-doc.org/rest.html)
* [bootstrap-themes](http://loose-bits.com/2013/04/10/sphinx-bootstrap-theme-bootswatch.html)
* [bootstrap-theme](http://loose-bits.com/2013/09/08/sphinx-bootstrap-theme-bootstrap-3.html)
* [bootstrap installation for sphinx](https://pypi.python.org/pypi/sphinx-bootstrap-theme/)

### Publish GitHub Page
```bash
sbt ghpagesPushSite
```

## Releasing

How to release a version to [Bintray](https://bintray.com/) and create
a release tag.

### Configuring your system

Add this to your global sbt configuration

```scala
credentials += Credentials("Bintray API Realm", "api.bintray.com", "youruser", "password")
```

and you need the `sbt-pgp` plugin, so add this to your global `plugins.sbt`

```scala
addSbtPlugin("com.typesafe.sbt" % "sbt-pgp" % "0.8.3")
```

* http://www.scala-sbt.org/0.13.2/docs/Detailed-Topics/Publishing.html
* http://www.scala-sbt.org/0.13.2/docs/Community/Bintray-For-Plugins.html
### Release and Publish

```bash
sbt release v0.7.2-RC1
```

### Create Release Notes

```bash
git clone git@github.com:muuki88/make-release-notes.git
cd make-release-notes
sbt 
> runMain BasicGithubReleeaseNotes -gh sbt/sbt-native-packager -p <previousTag> -n <releaseTag> -l /home/muki/Development/git/sbt-native-packager
```

Copy the output and go to [sbt-native-packager/releases](https://github.com/sbt/sbt-native-packager/releases) and click `Draft a new release`. Type-in the tag you created via the
`release` call and add the output for the `make-release-notes` project. 
