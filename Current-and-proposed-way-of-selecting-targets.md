The goal of this change is to resolve:

* https://github.com/gitlabform/gitlabform/issues/613
* https://github.com/gitlabform/gitlabform/issues/434

...in a way that will:

* cover all the mentioned cases,
* be consistent,
* be as elegant, concise and user-friendly as possible (= similar to other popular syntaxes for referring to hierarchical entities, like f.e. the [`.gitignore` patterns syntax](https://git-scm.com/docs/gitignore)),

Being backward compatible is NOT a goal.

# Example config

Let's assume that our `config.yaml` looks like this:

```yml
# (...)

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
* `ALL_DEFINED` then the `rootgroup/subgroup` IS included and the config is applied to it. The same with `ALL`.
* `rootgroup/subgroup` - the subgroup IS included in the target entities so it works too,
* `rootgroup` then the subgroup is NOT included in the effective entities lists - only the subprojects are included. I didn't expect that...

# Proposed behavior

Let's introduce a change in how the `target` is interpreted here:

* `ALL_DEFINED` and `ALL` - no changes,
* `rootgroup/subgroup` - apply *only* to this subgroup,
* `rootgroup` - apply *only* to this group,
* `rootgroup/*` - apply to `rootgroup` and its projects, but NOT the subgroups (and their projects),
* `rootgroup/**` - apply to `rootgroup` and all of its descendants.

# Details

In other words, when the context is referring to potentially both groups and projects (f.e. when running gitlabform OR in the `projects_and_groups` section): 

  * `*` - refers to all the groups and projects (when running GitLabForm this would NOT be allowed - using it would print help that would suggest using either `ALL` or `ALL_DEFINED`)

  * `<A>`, when A
    * ...is a project - refers only to this project,
    * ...is a group -  it refers only to this group
  * `<A>/*`, when A
    * ...is a project - it's an error, invalid reference,
    * ...is a group - it refers to this group and its projects, but NOT subgroups,
  * `<A>/**`, when A
    * ...is a project - it's an error, invalid reference,
    * ...is a group - it refers to this group, its projects, its subgroups, and their projects,

# Problems

## Using more than one

What should happen when you define some configs for some group/project using a few of the above syntaxes at the same time?
Imagine you have:
```yaml

projects_and_groups:
  'foo/bar':
    group_badges:
      # some config...
  'foo/bar/*':
    group_badges:
      # some config...
```
What should be the effective config for the group badges for the group `foo/bar` in this case?

**Proposed solution**: fail when your config contains it.

## Relationship of the `*` syntax and the `ALL`/`ALL_DEFINED`

These 2 types of syntax seem to be orthogonal... Maybe when running GitLabForm we should allow both, but treat them as:

* `*`-syntax - point to which entities should the change be applied to,
* ALL/ALL_DEFINED - whether only the explicitly defined in the config entities should be taken into account, or all that are under the explicitly defined too?

**Proposed solution**: let's not get into this, it's overcomplicating things without a real-world use case.

## The same syntax to point to subgroup and project

With a config like:
```yaml
projects_and_groups:
  'foo/bar':
    # some config...
```
...it's unclear if `foo/bar` is a subgroup or a project. It's not technically an issue as there can be only one entity under such path in a GitLab instance, but it may make the config harder to comprehend...

# Examples with the new syntax for the issues mentioned above

## Solution for #613

With the change above, the syntax:

`pipx run gitlabform 'csi/**'`

...would apply the configured changes to group `csi`, all of its projects, subgroups, their projects, etc.

(Note that we need to quote the target to avoid bash globbing.)

## Solution for #434

With the change above, the syntax:

```yaml
projects_and_groups:
   'gitlabform':
      group_badges:
        group-pipeline-status:
          name: "gitlabform/* Pipeline status"
          link_url: "https://my-url/%{project_path}/-/commits/%{default_branch}"
          image_url: "https://my-url/%{project_path}/badges/%{default_branch}/pipeline.svg"
```

...will make the group badges config applied *only* to the `gitlabform` group, but not its subgroups.
