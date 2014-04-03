The 0.7.0-RC2 Release brings with it support for the `java_server` archetype for Debian/RedHat based operating systems.  

For more information, please check out [the getting started guides](http://scala-sbt.org/sbt-native-packager).

#### Commits and the issues they fixed since v0.6.3

Issue(s) | Commit | Message
--- | --- | ---
 | [c132333a3a](https://github.com/sbt/sbt-native-packager/commit/c132333a3a) | <notextile>Handle the case where java arguments may have spaces.</notextile>
 | [fa09ebfdb8](https://github.com/sbt/sbt-native-packager/commit/fa09ebfdb8) | <notextile>change parameter ordering for rpmbuild, fixes ignoring arch on OSX</notextile>
 | [0d9d9a1cee](https://github.com/sbt/sbt-native-packager/commit/0d9d9a1cee) | <notextile>play pid file path fixed in /etc/default template</notextile>
 | [37c2054c26](https://github.com/sbt/sbt-native-packager/commit/37c2054c26) | <notextile>Finally fixing build</notextile>
 | [a33fcbf0e4](https://github.com/sbt/sbt-native-packager/commit/a33fcbf0e4) | <notextile>Fixing scriptlets and adding tests - Ordering for userdel/groupdel is crucial - </notextile>
 | [aea1a4743d](https://github.com/sbt/sbt-native-packager/commit/aea1a4743d) | <notextile>Fix Windows msi installer PATH entry</notextile>
 | [fbb6e436a5](https://github.com/sbt/sbt-native-packager/commit/fbb6e436a5) | <notextile>mistype fixed in rpm keys</notextile>
 | [8da3c13529](https://github.com/sbt/sbt-native-packager/commit/8da3c13529) | <notextile>Try to fix config so scripted arguments are passed.</notextile>
 | [ed74cb0884](https://github.com/sbt/sbt-native-packager/commit/ed74cb0884) | <notextile>fixed bad permissions for debian maintainer scripts</notextile>
 | [474c98f4a9](https://github.com/sbt/sbt-native-packager/commit/474c98f4a9) | <notextile>/var/log/app_name permissions fixed</notextile>
 | [89a881741b](https://github.com/sbt/sbt-native-packager/commit/89a881741b) | <notextile>Fixed commands that were changed from camel case to dash-separated in the usage,</notextile>
 | [10b87ecac9](https://github.com/sbt/sbt-native-packager/commit/10b87ecac9) | <notextile>minor style fix</notextile>
 | [195bf547f5](https://github.com/sbt/sbt-native-packager/commit/195bf547f5) | <notextile>small bug fix</notextile>
 | [d41b058b8b](https://github.com/sbt/sbt-native-packager/commit/d41b058b8b) | <notextile>restart option added to sysvinit script, bug with wrong name for sysvinit script</notextile>
 | [96a0043e62](https://github.com/sbt/sbt-native-packager/commit/96a0043e62) | <notextile>sbt downgraded to 0.12.4, test for sysvinit-deb fixed</notextile>
 | [fcdb8cb63c](https://github.com/sbt/sbt-native-packager/commit/fcdb8cb63c) | <notextile>error creating symlink when file exists fixed</notextile>




#### A big thank you to all the contributors!

\# | Author
---: | ---
59 | <notextile>Nepomuk Seiler</notextile>
36 | <notextile>Josh Suereth</notextile>
26 | <notextile>Alexey Kardapoltsev</notextile>
13 | <notextile>Alan Parkinson</notextile>
3 | <notextile>Didier Bathily</notextile>
3 | <notextile>Hermann Schwarting</notextile>
3 | <notextile>Ivan Frain</notextile>
2 | <notextile>tksk</notextile>
2 | <notextile>gregj</notextile>
1 | <notextile>Thomas Dufour</notextile>
1 | <notextile>interestincode</notextile>
1 | <notextile>Muki</notextile>
1 | <notextile>Alex Dupre</notextile>
1 | <notextile>Valentin Churavy</notextile>
1 | <notextile>Yann Simon</notextile>
1 | <notextile>Jentsch</notextile>
1 | <notextile>nemunaire</notextile>
1 | <notextile>Bryan Barkley</notextile>
1 | <notextile>Christopher Hunt</notextile>
1 | <notextile>cchampignon</notextile>
1 | <notextile>hackmann</notextile>
1 | <notextile>Jean-Fran&ccedil;ois Im</notextile>
1 | <notextile>Ragnar</notextile>
