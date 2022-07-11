### Debug migrations

1. A test project, having an old version of igniteui-angular (with some old properties, events, and classes), on which the migrations are to be applied.
2. `npm i ts-node` - executed on the test project.
3. In `igniteui-angular` repo, check the 'Run migration' step in the [launch.json](https://github.com/IgniteUI/igniteui-angular/blob/master/.vscode/launch.json) and modify steps, according to the local directories for the test project and `igniteui-angular` repo and migrations entry point.
4. Put a breakpoint and start debugging.

### Debug `ng add` schematics in igniteui-angular

1. A test project, created with ng CLI (using `ng new` command), on which the 'ng add' schematic is to be applied.
2. `npm i ts-node` - executed on the test project.
3. In `igniteui-angular` repo, check the 'Run schematics' step in the [launch.json](https://github.com/IgniteUI/igniteui-angular/blob/master/.vscode/launch.json) and modify steps, according to the local directories for the test project and `igniteui-angular` repo and schematics entry point.
4. Put a breakpoint and start debugging.

### Debug schematics in igniteui-cli (ng-new, cli-config)
1. Use the test project from __Debug `ng add` schematics in igniteui-angular__ section above. 
2. You need to commit the changes to the test project in order to check the new changes coming from the igniteui-cli schematics.
3. In `igniteui-cli` repo, check the `Run schematics:ng-new` or `Run schematics:cli-config` step in the [launch.json](https://github.com/IgniteUI/igniteui-cli/blob/master/.vscode/launch.json) and modify steps, according to the local directories for the test project and `igniteui-cli` repo and schematics entry point.
4. Put a breakpoint and start debugging.

