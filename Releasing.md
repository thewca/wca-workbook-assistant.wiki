1. Bump the version number in [build.properties](https://github.com/thewca/wca-workbook-assistant/blob/master/build.properties).
2. Build the jar file: `ant package`* (builds into the `target` directory).
3. Tag and push the new tag: `git tag $(echo 'v'$(grep -Po '(?<=version=)(.*)' build.properties)) && git push --tags upstream HEAD:master`
4. Create a release on GitHub: https://github.com/thewca/wca-workbook-assistant/releases/new.
5. Send in a PR to the WCA website. See [this example PR](https://github.com/thewca/worldcubeassociation.org/pull/1957).

*There is an Ant build script called `build.xml` in the root directory of the project. The default target generates an executable jar file under the `target` directory. The build script uses the Proguard obfuscator to merge all the third party libraries and the application code in to one jar file. This usually takes quite a bit of memory, so it is advisable to set the `ANT_OPTS` environment variable and give Ant some more heap space, like such:

    export ANT_OPTS=-Xmx256m