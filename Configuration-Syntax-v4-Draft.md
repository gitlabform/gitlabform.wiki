This purpose of this page is to have a place to document to draft of the Configuration Syntax v4 (for next major version GitLabForm). The placeholder issue is [#331](https://github.com/gitlabform/gitlabform/issues/331).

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
  
**Alternatives for include/exclude**

Would this work?
* include id: 3123211 #only numbers (can a group/project name contain only numbers? I think so.)
* include name: "some_project"
* include regexp: "regexp: projects/.*" or "/projects.*/" (what should identify a regexp from an id or path)

Note: # Name can contain only letters, digits, emojis, _, ., -, <space>. It must start with letter, digit, emoji or _
# check that it is valid? ^[a-zA-Z0-9_<emoji>][a-zA-Z0-9_.-<emoji> ]*

If I understand this correctly we can use the **implicit resolver **for where we would create three different Python objects for id, name and regexp, so that is transparent for the user:

**Explicit includes/excludes**
- id: projectId
- name: projectName
- regexp: <PCRCE2>                  # should regexp match on id, name or both
# possibly
- regexp-id: <PCRE2>                # regexp match on id
- regexp-name: <PCRE2>              # regexp match on name
- regexp: <PCRE2>"                  # regexp match on id and name

- include: projectId                # implicit regexp: \d+
- include: projectName              # implicit, if not a number (=id) then assume project name (or can we differ from regexp?)



### alternative #2 for group/project names/ids/regexps and matching with LISTS

namespaces:
    “description/name for some rules”:
      include:
        ids: [ 213, 99 ]
        names: [ "name1", "name2" ]
        regexp: [ "someregexp" ]

### alternative #3 combo of #1 and #2 but with combined includes list:

namespaces:
    “description/name for some rules”:
      includes: [ "id: 239", "id: 99", “name: name1", "name: name2", “regexp: <PCRE2>” ]

### alternative #4 combo #1 and #2 but with individual includes list:

namespaces:
    “description/name for some rules”:
      includes-ids: [ 213, 99]
      includes-names: [ “name1", "name2" ]
      includes-regexp: [ “<PCRE2>” ]    # possibly [ “<PCRE2>/”, “<PCRE2>” ]

```

