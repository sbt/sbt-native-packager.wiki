The 0.7.0-RC2 Release brings with it support for the `java_server` archetype for Debian/RedHat based operating systems.  

For more information, please check out [the getting started guides](http://scala-sbt.org/sbt-native-packager).

#### Commits and the issues they fixed since v0.6.3

Issue(s) | Commit | Message
--- | --- | ---
 | [4391fbcbfa](https://github.com/sbt/sbt-native-packager/commit/4391fbcbfa) | <notextile>Didn't ammend the last fix</notextile>
[232](https://github.com/sbt/sbt-native-packager/issues/232) | [cc6c2a71bc](https://github.com/sbt/sbt-native-packager/commit/cc6c2a71bc) | <notextile>FIX #211 and #232. Checking $java_args[@] for memory settings, too.</notextile>
 | [586a4292d6](https://github.com/sbt/sbt-native-packager/commit/586a4292d6) | <notextile>Fix typos</notextile>
[227](https://github.com/sbt/sbt-native-packager/issues/227) | [0e3a14865d](https://github.com/sbt/sbt-native-packager/commit/0e3a14865d) | <notextile>Adding documentation in universal getting started guide. FIX #227</notextile>
[235](https://github.com/sbt/sbt-native-packager/issues/235) | [64472cb75d](https://github.com/sbt/sbt-native-packager/commit/64472cb75d) | <notextile>New setting daemonShell. Used in debian package to create user with specified sh</notextile>
[228](https://github.com/sbt/sbt-native-packager/issues/228) | [f12c5e15fe](https://github.com/sbt/sbt-native-packager/commit/f12c5e15fe) | <notextile>Fix for RPM error &quot;Unable to open temp file&quot; #228</notextile>
[228](https://github.com/sbt/sbt-native-packager/issues/228) | [cae884da0e](https://github.com/sbt/sbt-native-packager/commit/cae884da0e) | <notextile>Fix for RPM error &quot;Unable to open temp file&quot; #228</notextile>
[228](https://github.com/sbt/sbt-native-packager/issues/228) | [1069af5c43](https://github.com/sbt/sbt-native-packager/commit/1069af5c43) | <notextile>Fix for RPM error &quot;Unable to open temp file&quot; #228</notextile>
 | [d76f6f34b6](https://github.com/sbt/sbt-native-packager/commit/d76f6f34b6) | <notextile>Fixing error with brpJavaRepack setting and add regression test</notextile>
 | [3b7c2438a4](https://github.com/sbt/sbt-native-packager/commit/3b7c2438a4) | <notextile>Fixing tests. rpmScriptsDirectory SettingKey was overriding the debianControlFil</notextile>
 | [2e093bdf09](https://github.com/sbt/sbt-native-packager/commit/2e093bdf09) | <notextile>Fixing wrong-variable error</notextile>
[214](https://github.com/sbt/sbt-native-packager/issues/214) | [9dadc29296](https://github.com/sbt/sbt-native-packager/commit/9dadc29296) | <notextile>FIX #214 Making rpm scriptlets overrideable</notextile>
 | [6a10cdda25](https://github.com/sbt/sbt-native-packager/commit/6a10cdda25) | <notextile>wrong permissions for /usr/share/app_name fixed</notextile>
 | [986ee3b93e](https://github.com/sbt/sbt-native-packager/commit/986ee3b93e) | <notextile>Fix type</notextile>
[205](https://github.com/sbt/sbt-native-packager/issues/205) | [c132333a3a](https://github.com/sbt/sbt-native-packager/commit/c132333a3a) | <notextile>Handle the case where java arguments may have spaces.</notextile>
[203](https://github.com/sbt/sbt-native-packager/issues/203) | [daad0bbb69](https://github.com/sbt/sbt-native-packager/commit/daad0bbb69) | <notextile>FIX #203 Adding check for java 8</notextile>
[175](https://github.com/sbt/sbt-native-packager/issues/175) | [cf97029b6e](https://github.com/sbt/sbt-native-packager/commit/cf97029b6e) | <notextile>Fixes #175 - Staging does not clear previous files.</notextile>
[195](https://github.com/sbt/sbt-native-packager/issues/195) | [a548d95043](https://github.com/sbt/sbt-native-packager/commit/a548d95043) | <notextile>Fix #195 Adding rpmBrpJavaRepackJars setting to trigger faster rpm builds</notextile>
 | [fa09ebfdb8](https://github.com/sbt/sbt-native-packager/commit/fa09ebfdb8) | <notextile>change parameter ordering for rpmbuild, fixes ignoring arch on OSX</notextile>
 | [0d9d9a1cee](https://github.com/sbt/sbt-native-packager/commit/0d9d9a1cee) | <notextile>play pid file path fixed in /etc/default template</notextile>
[173](https://github.com/sbt/sbt-native-packager/issues/173) | [74f22c2136](https://github.com/sbt/sbt-native-packager/commit/74f22c2136) | <notextile>Update README.md</notextile>
 | [37c2054c26](https://github.com/sbt/sbt-native-packager/commit/37c2054c26) | <notextile>Finally fixing build</notextile>
 | [892e9fbb20](https://github.com/sbt/sbt-native-packager/commit/892e9fbb20) | <notextile>Fixing tests</notextile>
 | [a33fcbf0e4](https://github.com/sbt/sbt-native-packager/commit/a33fcbf0e4) | <notextile>Fixing scriptlets and adding tests - Ordering for userdel/groupdel is crucial - </notextile>
[149](https://github.com/sbt/sbt-native-packager/issues/149) | [13fe73d047](https://github.com/sbt/sbt-native-packager/commit/13fe73d047) | <notextile>Fix #149 First draft of rpm systemV init script</notextile>
 | [4a9708bb6d](https://github.com/sbt/sbt-native-packager/commit/4a9708bb6d) | <notextile>Fixing comments</notextile>
 | [3a5e0440c4](https://github.com/sbt/sbt-native-packager/commit/3a5e0440c4) | <notextile>issue-161: Fix the case where a directory mapped does not have parent.</notextile>
 | [aea1a4743d](https://github.com/sbt/sbt-native-packager/commit/aea1a4743d) | <notextile>Fix Windows msi installer PATH entry</notextile>
 | [fbb6e436a5](https://github.com/sbt/sbt-native-packager/commit/fbb6e436a5) | <notextile>mistype fixed in rpm keys</notextile>
[112](https://github.com/sbt/sbt-native-packager/issues/112) | [81fa4ad1db](https://github.com/sbt/sbt-native-packager/commit/81fa4ad1db) | <notextile>FIX #112 Adding BuildArch to the spec file</notextile>
 | [bbfce5b55c](https://github.com/sbt/sbt-native-packager/commit/bbfce5b55c) | <notextile>Fixing travis build</notextile>
[151](https://github.com/sbt/sbt-native-packager/issues/151) | [ffdd29b7dd](https://github.com/sbt/sbt-native-packager/commit/ffdd29b7dd) | <notextile>Fix #151 Link is now absolute again. This logic really needs a refactoring.</notextile>
[37](https://github.com/sbt/sbt-native-packager/issues/37) | [acfd0806d0](https://github.com/sbt/sbt-native-packager/commit/acfd0806d0) | <notextile>Fix #37 Adding meaningful logging, when packageDescription in Debian is empty</notextile>
[90](https://github.com/sbt/sbt-native-packager/issues/90) | [1203266a46](https://github.com/sbt/sbt-native-packager/commit/1203266a46) | <notextile>FIX #90 Adding memory unit for `-mem` option in bash script</notextile>
[98](https://github.com/sbt/sbt-native-packager/issues/98) | [d13440b988](https://github.com/sbt/sbt-native-packager/commit/d13440b988) | <notextile>Fix #98 java server type includes /etc/default by default</notextile>
[99](https://github.com/sbt/sbt-native-packager/issues/99) | [4e63c75112](https://github.com/sbt/sbt-native-packager/commit/4e63c75112) | <notextile>REmove `exec` from bash script.</notextile>
 | [8532b35ee2](https://github.com/sbt/sbt-native-packager/commit/8532b35ee2) | <notextile>Fixing typo</notextile>
 | [5fd21211ce](https://github.com/sbt/sbt-native-packager/commit/5fd21211ce) | <notextile>Fixed some layout issues</notextile>
 | [8da3c13529](https://github.com/sbt/sbt-native-packager/commit/8da3c13529) | <notextile>Try to fix config so scripted arguments are passed.</notextile>
 | [1e84f2686a](https://github.com/sbt/sbt-native-packager/commit/1e84f2686a) | <notextile>Fix typo in travis config.</notextile>
 | [6c724d9cde](https://github.com/sbt/sbt-native-packager/commit/6c724d9cde) | <notextile>Fixed missing user name when checking if a user already exists</notextile>
 | [facd5e3e72](https://github.com/sbt/sbt-native-packager/commit/facd5e3e72) | <notextile>Fixed lintian warning 'symlink-should-be-relative' for the symlinks between /usr</notextile>
 | [fa4c2e3c36](https://github.com/sbt/sbt-native-packager/commit/fa4c2e3c36) | <notextile>Fixed lintian error 'file-in-etc-not-marked-as-conffile' for Upstart and SystemV</notextile>
 | [61d4f3b21c](https://github.com/sbt/sbt-native-packager/commit/61d4f3b21c) | <notextile>Fix location of templates to match documentation.</notextile>
[118](https://github.com/sbt/sbt-native-packager/issues/118) | [699e24b13e](https://github.com/sbt/sbt-native-packager/commit/699e24b13e) | <notextile>Fixes #118</notextile>
 | [ed74cb0884](https://github.com/sbt/sbt-native-packager/commit/ed74cb0884) | <notextile>fixed bad permissions for debian maintainer scripts</notextile>
[6](https://github.com/sbt/sbt-native-packager/issues/6) | [36fba35bb3](https://github.com/sbt/sbt-native-packager/commit/36fba35bb3) | <notextile>Fix #6 Adding withContents() method</notextile>
[6](https://github.com/sbt/sbt-native-packager/issues/6) | [a41d5e3158](https://github.com/sbt/sbt-native-packager/commit/a41d5e3158) | <notextile>Fix #6 Implement packageDirectoryAndContentsMapping feature</notextile>
 | [474c98f4a9](https://github.com/sbt/sbt-native-packager/commit/474c98f4a9) | <notextile>/var/log/app_name permissions fixed</notextile>
 | [89a881741b](https://github.com/sbt/sbt-native-packager/commit/89a881741b) | <notextile>Fixed commands that were changed from camel case to dash-separated in the usage,</notextile>
 | [10b87ecac9](https://github.com/sbt/sbt-native-packager/commit/10b87ecac9) | <notextile>minor style fix</notextile>
 | [0f1e0c7186](https://github.com/sbt/sbt-native-packager/commit/0f1e0c7186) | <notextile>Fixed: user defined scripts in debian overridden by generated files</notextile>
 | [195bf547f5](https://github.com/sbt/sbt-native-packager/commit/195bf547f5) | <notextile>small bug fix</notextile>
 | [d41b058b8b](https://github.com/sbt/sbt-native-packager/commit/d41b058b8b) | <notextile>restart option added to sysvinit script, bug with wrong name for sysvinit script</notextile>
 | [96a0043e62](https://github.com/sbt/sbt-native-packager/commit/96a0043e62) | <notextile>sbt downgraded to 0.12.4, test for sysvinit-deb fixed</notextile>
 | [fcdb8cb63c](https://github.com/sbt/sbt-native-packager/commit/fcdb8cb63c) | <notextile>error creating symlink when file exists fixed</notextile>
 | [512482f824](https://github.com/sbt/sbt-native-packager/commit/512482f824) | <notextile>Fix wrong String.replaceAll in JavaAppBatScript.makeWindowsRelativeClasspathDefi</notextile>
[68](https://github.com/sbt/sbt-native-packager/issues/68) | [12594aebab](https://github.com/sbt/sbt-native-packager/commit/12594aebab) | <notextile>Clarify java-server support in README.</notextile>
 | [e620a72404](https://github.com/sbt/sbt-native-packager/commit/e620a72404) | <notextile>Fix duplicate jar name when artifact classifier is used</notextile>
 | [51fe27ac06](https://github.com/sbt/sbt-native-packager/commit/51fe27ac06) | <notextile>Fixing debian package installation/deinstallation, when service start/stop fails</notextile>




#### A big thank you to all the contributors!

\# | Author
---: | ---
74 | <notextile>Nepomuk Seiler</notextile>
36 | <notextile>Josh Suereth</notextile>
29 | <notextile>Alexey Kardapoltsev</notextile>
13 | <notextile>Alan Parkinson</notextile>
3 | <notextile>Didier Bathily</notextile>
3 | <notextile>Hermann Schwarting</notextile>
3 | <notextile>Graham Rhodes</notextile>
3 | <notextile>Ivan Frain</notextile>
2 | <notextile>Paolo G. Giarrusso</notextile>
2 | <notextile>tksk</notextile>
2 | <notextile>gregj</notextile>
1 | <notextile>Thomas Dufour</notextile>
1 | <notextile>interestincode</notextile>
1 | <notextile>David Rousselie</notextile>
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