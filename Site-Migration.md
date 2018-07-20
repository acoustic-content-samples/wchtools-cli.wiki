The wchtools-cli can be used to assist in migration of WCH artifacts and sites from one environment to another.

Assuming the developer has made updates to the artifacts locally or in a developer specific WCH tenant and wants to migrate those changes forward to the next environment, there are several commands that can facilitate this action.

First, assume the developer has a local working directory with the set of artifacts that he has been working on and exist in the first (source) environment.  The developer may have populated these artifacts in his local working directory using a pull command.  For example:

> wchtools pull -A --url &lt;env1&gt; --dir &lt;env1dir&gt;

First, the compare command can be run to compare the artifacts between the two environments.  For example:
> wchtools compare -A --source &lt;env1dir&gt; --target &lt;env2&gt; --write-manifest my_udpates --write-deletions-manifest my_deletions

This will generate 2 manifest files, the my_updates manifest will contain a list of all of the artifacts that are new or changed between the environments.  And the my_deletions manifest will contain a list of all of the artifacts that exist in the target environment but have been removed from the source.

Next, the push command can be run to push these updates into the target environment.  For example:
> wchtools push -A --url &lt;env2&gt; --dir &lt;env1dir&gt; --manifest my_updates

Finally, the delete command can optionally be run to remove those artifacts that only exist in the target environment.  For example:
> wchtools delete --url &lt;env2&gt; --manifest my_deletions --preview

And finally, after previewing the proposed deletions:
> wchtools delete --url &lt;env2&gt; --manifest my_deletions

## Migrating only specific artifact types

If the developer is working with only a subset of artifacts, perhaps only web assets, layouts and layout mappings, the use of the artifact type specifiers should be consistent throughout the commands described above.  So, rather than using -A to pull, compare and push all authoring artifacts, the developer may use -wlm in each of these commands to specify that only managed content assets, web assets and types would be pulled to the local working directory, compared with the target environment and pushed to the target environment.