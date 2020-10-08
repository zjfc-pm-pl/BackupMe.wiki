# Smart ignore conditions
| Target object | **Type** | Condition |
| ------------- | -------- | --------- |
| `/players/` | **Directory** | The save player data option is false in `pocketmine.yml` |
| `/whitelist.txt` | **File** | The whitelist option is false in `server.properties` |
| `/resource_packs/` | **Directory** | No valid resource packs is found in the resource stack |
# backupignore.gitignore
You can input certain rules to prevent the backup archiver from adding that file to the backup archive file.

*This file is using the [GitIgnore](https://git-scm.com/docs/gitignore) syntax**
***(I will replace this with another file pattern regex system since this thing requires an additional [GitIgnoreChecker](https://github.com/inmarelibero/gitignore-checker/) library and causes many issues when this plugin is running on other OS such as Windows)***
## Example rules *(For people who have never used the GitIgnore syntax before)*
| Rules | What this rule means |
| ----- | -------------------- |
| `/plugins/` | The `plugins` directory at the backup source directory |
| `plugins/` | All the `plugins` directory no matter where it is |
| `/plugin.phar` | The `plugin.phar` file at the backup source directory |
| `plugin.phar` | The `plugin.phar` file at anywhere |
| `plugin.*` | The `plugin` file but any file extension names will match this rule |
| `*.phar` | Any .phar files |
| `!worlds/*` | None of all in any of the `worlds` directory |