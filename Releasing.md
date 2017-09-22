1. Bump the version number in [build.properties](https://github.com/thewca/wca-workbook-assistant/blob/master/build.properties).
2. Build the jar file: `ant package`* (builds into the `target` directory).
3. Create a release on GitHub: https://github.com/thewca/wca-workbook-assistant/releases/new.
4. Update worldcubeassociation.org (see [example PR](https://github.com/thewca/worldcubeassociation.org/pull/1957)):
  * [wca-workbook-assistant-*.jar](https://github.com/thewca/worldcubeassociation.org/blob/master/WcaOnRails/public/files/).
  * [wca_workbook_assistant.html.erb](https://github.com/thewca/worldcubeassociation.org/blob/master/WcaOnRails/app/views/static_pages/wca_workbook_assistant.html.erb)
  * [wca_workbook_assistant_versions.html.erb](https://github.com/thewca/worldcubeassociation.org/blob/master/WcaOnRails/app/views/static_pages/wca_workbook_assistant_versions.html.erb).

*There is an Ant build script called `build.xml` in the root directory of the project. The default target generates an executable jar file under the `target` directory. The build script uses the Proguard obfuscator to merge all the third party libraries and the application code in to one jar file. This usually takes quite a bit of memory, so it is advisable to set the `ANT_OPTS` environment variable and give Ant some more heap space, like such:

    export ANT_OPTS=-Xmx256m