# Assumptions

Config:

```yml
projects_and_groups:
  'rootgroup/subgroup/*':
    group_badges:
      group-mybadge:
        name: "Should be a Group badge of the subgroup"
        link_url: "https://linkurl"
        image_url: "https://imageurl"
```

# Current behavior

As of v3.4.3:

When you run GitLabForm with the `target` argument set to:
* `ALL_DEFINED` then the `rootgroup/subgroup` IS included and the config is applied. It for `ALL` too.
* `rootgroup/subgroup` - the subgroup IS included in the target entities so it works too,
* `rootgroup` then the subgroup is NOT included in the effective entities lists - only the subprojects are included. I didn't expect that...

# Proposed

* `ALL_DEFINED` and `ALL` - no changes,
* `rootgroup/subgroup` - no changes,
* `rootgroup` - ???