This purpose of this page is to have a place to document to draft of the Configuration Syntax v5 (for next major version GitLabForm). The placeholder issue is [#331](https://github.com/gitlabform/gitlabform/issues/331).

# Current Draft Configuration Syntax v5
```
namespaces:
  groups:
    “description/name for some group rules”: !do-not-allow-inherit-overwrite  
      # syntax for include/exclude here (see alternatives below)
            
  projects:
    “description/name for some project rules”:
      # syntax for include/exclude here (see alternatives below)

      members:
        !do_not_inherit enforce: true

  personal_projects: # can this be handled under regular projects?
 ```
## Limitations

### Limitations on project and group names

GitLab source: [Limitations on project and group names](https://docs.gitlab.com/ee/user/reserved_names.html#limitations-on-project-and-group-names)

- Special characters are not permitted at the start or end of project or group names. They are permitted in any other location of the name.
- Project or group names cannot end in .git or .atom.
- Project or group names can only contain letters, digits, emojis, “_”, “.”, “+”, dashes, or spaces.
- Paths can only contain letters, digits, “_”, “-“, and “.”

Note (source?):

1. Name can contain only letters, digits, emojis, _, ., -, <space>. It must start with letter, digit, emoji or _ 
2. More restrictions on name coming '[Do not allow special characters in new project names due container registry]
](https://gitlab.com/gitlab-org/gitlab/-/issues/349047)'
## Alternatives for include/exclude

GitLabForm should handle at least:
* group/project ids: 3123211 
* group/project name: "some_project"
* regexp (id, name, both): "<PCRE2>"

If I understand this correctly we can Ruamel YAMLs **implicit resolver**for where we would create three different Python objects for id, name and regexp, so that is transparent for the user:

**Explicit includes/excludes:**

- id: projectId
- name: projectName
- regexp: <PCRCE2>                  # should regexp match on id, name or both

**or**

- regexp-id: <PCRE2>                # regexp match on id
- regexp-name: <PCRE2>              # regexp match on name
- regexp: <PCRE2>"                  # regexp match on id and name

**Implicit includes/excludes:**

It maybe be unclear to the user and hence better to be explicit. 

- include: projectId                # implicit regexp: \d+
- include: projectName              # implicit, if not a number (=id) then assume project name (can we differ from regexp?)

### Alternative #1 separate keys for ids/names/regexps in lists
    
```
namespaces:
    “description/name for some rules”:
      include:
        ids: [ 213, 99 ]
        names: [ "name1", "name2" ]
        regexp: [ "PCRE2" ]
```

### Alternative #2 - combined includes list

```
namespaces:
    “description/name for some rules”:
      includes: [ "id: 239", "id: 99", “name: name1", "name: name2", “regexp: <PCRE2>” ]
```

### Extend to project api filters

Ability to retrieve projects using various filter option instead of being restricted to just topic (see [h  ere](https://docs.gitlab.com/ee/api/projects.html#list-all-projects)):

- archived
- id_after
- id_before
- imported
- last_activity_after
- last_activity_before
- membership
- min_access_level
- owned
- starred
- topic
- topic_id
- visibility
- with_issues_enabled
- with_merge_requests_enabled
- with_programming_language

That is,

- id: projectId
- name: projectName
- regexp: <PCRCE2>                  # should regexp match on id, name or both
- archived|owned|starred|topic etc (should not be harded but used "raw mode")

## Inheritance:

Shall be available for every configuration option, i.e.:

- a group/project
- "api groups": project_settings, secret_variables, deploy_keys, members etc)
- individual settings: default_branch, commit_message_regex etc

GitLabForm needs to handle inheritance:

- normal inheritance: inherit
- forced inheritance: do-not-allow-inherit-overwrite
- do not inherit: do-not-inherit

### Syntax for inheritance using custom implicit resolver

It's a little clumpsy but I really like the fact that it doesn't have an impact on normal use-case.
It does mean that we would have to register functions for do_not_inherit, force-inherit etc.
I'm not good enough at Python (at least not to solve it instantly):
* https://stackoverflow.com/questions/67041211/how-do-i-avoid-global-state-when-using-custom-constructors-in-ruamel-yaml
* https://pyyaml.docsforge.com/master/api/yaml/add_multi_constructor/
* [A Powerful Python Trick: Custom YAML tags & PyYAML](https://matthewpburruss.com/post/yaml/)
* https://stackoverflow.com/questions/73749807/implicit-resolvers-and-robust-representers-for-human-friendly-tuple-and-np-array

See explanation using (verbatim) tags: [here](https://github.com/yaml/pyyaml/issues/457#issuecomment-1030672352)
* https://yaml.org/type/

```
 someKey: !do_not_inherit [ !tag taggedValue ]
```