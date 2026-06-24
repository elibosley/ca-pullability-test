# CA Pullability Test

A throwaway Community Applications repository for testing the submission-time
image/plugin **pullability gate**.

| Item | Expected verdict |
| --- | --- |
| `templates/working-app.xml` (linuxserver/nginx:latest) | pullable |
| `templates/broken-app.xml` (non-existent image) | **not pullable → blocks** |
| `plugins/working-plugin.xml` (hosted `working.plg`) | pullable |
| `plugins/broken-plugin.xml` (404 PluginURL) | **not pullable → blocks** |
