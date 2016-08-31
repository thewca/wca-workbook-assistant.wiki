1. Bump the version number in [build.properties](https://github.com/cubing/wca-workbook-assistant/blob/master/build.properties).
2. Build the jar file: `ant package`. (?)
3. Create a release on GitHub: https://github.com/cubing/wca-workbook-assistant/releases/new.
4. Update worldcubeassociation.org:
  * The jar file on worldcubeassociation.org: https://github.com/cubing/worldcubeassociation.org/blob/master/WcaOnRails/public/files/wca-workbook-assistant-2.3.jar.
  * [wca_workbook_assistant.html.erb](https://github.com/cubing/worldcubeassociation.org/blob/master/WcaOnRails/app/views/static_pages/wca_workbook_assistant.html.erb)
  * [wca_workbook_assistant_versions.html.erb](https://github.com/cubing/worldcubeassociation.org/blob/master/WcaOnRails/app/views/static_pages/wca_workbook_assistant_versions.html.erb).