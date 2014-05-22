This should provide some information on how to contribute, develop and do stuff around `sbt-native-packager`.


## Documentation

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

* http://loose-bits.com/2013/04/10/sphinx-bootstrap-theme-bootswatch.html
* http://loose-bits.com/2013/09/08/sphinx-bootstrap-theme-bootstrap-3.html
* https://pypi.python.org/pypi/sphinx-bootstrap-theme/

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
> runMain BasicGithubReleeaseNotes -gh sbt/sbt-native-packger -p <previousTag> -n <releaseTag> -l /home/muki/Development/git/sbt-native-packager
```

Copy the output and create a wiki page for this release.
