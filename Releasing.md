1. Bump the version number in [build.properties](https://github.com/cubing/wca-workbook-assistant/blob/master/build.properties).
2. Build the jar file: `ant package` (builds into the `target` directory).
3. Create a release on GitHub: https://github.com/cubing/wca-workbook-assistant/releases/new.
4. Update worldcubeassociation.org:
  * [wca-workbook-assistant-*.jar](https://github.com/cubing/worldcubeassociation.org/blob/master/WcaOnRails/public/files/).
  * [wca_workbook_assistant.html.erb](https://github.com/cubing/worldcubeassociation.org/blob/master/WcaOnRails/app/views/static_pages/wca_workbook_assistant.html.erb)
  * [wca_workbook_assistant_versions.html.erb](https://github.com/cubing/worldcubeassociation.org/blob/master/WcaOnRails/app/views/static_pages/wca_workbook_assistant_versions.html.erb).