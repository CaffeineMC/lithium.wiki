You can disable lithium's features from your fabric-mod.json. The intended use is avoid mod incompatibilities when there is no other way to make the mods work together. To disable a feature you can add a custom tag to your fabric-mod.json file (example to disable `alloc.composter`). A message about the mod overrides is printed to console on startup.


```json
"custom": {
  "lithium:options": {
    "mixin.alloc.composter": false
  }
}
```

[Untested, open an issue if this doesn't work]
For Neoforge, this needs to go into your toml file:

```
["lithium:options"] "mixin.alloc.composter" = false
```

Previous versions of this page were missing the "mixin."-prefix. If the declared option is not found, Lithium will automatically prefix "mixin." in versions >= 0.14.2.