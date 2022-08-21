This purpose of this page is to have a place to document to draft of the Configuration Syntax v4 (for next major version GitLabForm). The placeholder issue is [#331](https://github.com/gitlabform/gitlabform/issues/331).

```
# This key is required in configs for GitLabForm version 2.x.x
# This ensures that when the application behavior changes
# you won't apply unexpected configuration to your GitLab instance.
config_version: 3

# This key prevents GitLabForm from actually using this config.
# Please remove it if you create your config as a copy of this file.
example_config: true

# GitLab API access config
gitlab:
  # You can also set in your environment GITLAB_URL
  url: https://gitlab.yourcompany.com
  
  # You can also set in your environment GITLAB_TOKEN
  # this can be both private token OR OAuth2 access token
  token: "<private token of an admin user>"
  
  # SSL will be verified by default, you can turn checks off by passing `ssl_verify: false`
  ssl_verify: true
  # timeout, defaults to 10
  timeout: 10

# tags that can be used below the namespaces hierarchy:
# !do-not-allow-inherit-overwrite
# !do-not-inherit


namespaces:
  groups:

    “description/name for some group rules”:
      include: #can we fit name, id and regexp in this some how?
      exclude: #can we fit name, id and regexp in this some how?
          
      # https://docs.gitlab.com/ee/api/members.html#add-a-member-to-a-group-or-project
      # note: removing members from the config DOES NOT remove their access unless "enforce" flag is set to true!
      members:
        enforce: true
        
      # *** This section requires GitLab Premium (paid) ***
      # keys are only used as labels in this config, values are as described at
      # https://docs.gitlab.com/ee/api/groups.html#add-ldap-group-link-with-cn-or-filter
      !do-not-allow-inherit-overwrite group_ldap_links:        

      #see https://docs.gitlab.com/ee/api/groups.html#update-group
      group:
        prevent_sharing_groups_outside_hierarchy: true


      #https://docs.gitlab.com/ee/api/group_level_variables.html#create-variable
      variables:
     
    
  projects:

    “description/name for some project rules”:

      # https://docs.gitlab.com/ee/api/members.html#add-a-member-to-a-group-or-project
      # note: removing members from the config DOES NOT remove their access unless "enforce" flag is set to true!
      members:
        !do_not_inherit enforce: true


      #https://docs.gitlab.com/ee/api/projects.html#edit-project
      project:
        # https://docs.gitlab.com/ee/user/packages/container_registry/reduce_container_registry_storage.html#use-the-cleanup-policy-api
        container_expiration_policy_attributes:

      # *** This section requires GitLab Premium (paid) ***
      #https://docs.gitlab.com/ee/api/projects.html#push-rules
      push_rules:
      
      # *** This section requires GitLab Premium (paid) ***
        # https://docs.gitlab.com/ee/api/merge_request_approvals.html#change-configuration
        # (note that some Merge Requests-related settings are set in project_settings! read linked gitlab API docs for details)
      merge_requests:

      # https://docs.gitlab.com/ee/api/protected_branches.html
      # the access level are as their names listed in https://docs.gitlab.com/ee/api/members.html
      branches:

      #https://docs.gitlab.com/ee/api/project_level_variables.html#create-variable
      variables:

      # keys names are tags names and values are as parameters described at
      # https://docs.gitlab.com/ee/api/protected_tags.html
      tags:
        "v*":
          protected: true
          create_access_level: maintainer


      # In GitLab 14.4, the services endpoint was renamed to integrations.
      # Calls to the Integrations API can be made to both /projects/:id/services and /projects/:id/integrations.
      # The examples in this document refer to the endpoint at /projects/:id/integrations.
      # service names are as in the endpoints described at https://docs.gitlab.com/ee/api/integrations.html
      # hashes under those name correspond to the parameters described for given service there
      # except where services are deleted with `delete: true`
      integrations:
        slack:
          delete: true
        drone-ci:
          delete: true
        jira:
          active: true
          url: https://jira.yourcompany.com
          username: foo
          password: bar      

      # key names here are hook URLs and values are as parameters described at
      # https://docs.gitlab.com/ee/api/projects.html#edit-project-hook
      # except where hooks are deleted with `delete: true`
      hooks:
        "http://host.domain.com/some-old-hook-you-want-to-remove-from-config":
          delete: true
        "http://127.0.0.1:5000/hooks/merge-request":
          push_events: false # this is set to true by GitLab API by default
          merge_requests_events: true
          token: some_secret_auth_token

  personal_projects:
 
  


namespaces:
  !do-not-allow-inherit-overwrite groups:

    !do-not-allow-inherit-overwrite “description/name for some group rules”:
      include: #can we fit name, id and regexp in this some how?
      exclude: #can we fit name, id and regexp in this some how?
      
Would this work?
include: 3123211 #only numbers (can a group/project name contain only numbers?)
include: "some_project"
include: "regexp: projects/.*"


If I understand this correctly we can use the implicit resolver for where we would create three different Python objects for id, name and regexp, so that is transparent for the user:

- include: projectId                #implicit regexp: \d+
- include: id: projectId            #explicit
# Name can contain only letters, digits, emojis, _, ., -, <space>. It must start with letter, digit, emoji or _
# check that it is valid? ^[a-zA-Z0-9_<emoji>][a-zA-Z0-9_.-<emoji> ]*
- include: projectName              # implicit, if not a number (=id) then assume project name (or can we differ from regexp?)
- include: name: projectName        # explicit
- include: "/<PCRCE2>/"             # should regexp match on id, name or both
- include: "regexp: <PCRCE2>"       # should regexp match on id, name or both
# possibly
- include: "regexp-id: <PCRE2>"     # regexp match on id
- include: "regexp-name: <PCRE2>"   # regexp match on name
- include: "regexp: <PCRE2>"        # regexp match on id and name

### alternative #2 for group/project names/ids/regexps and matching with LISTS

namespaces:
  !do-not-allow-inherit-overwrite groups:
    

    “description/name for some rules”:
      include:
        ids: [ 213, 99 ]
        names: [ "name1", "name2" ]
        regexp: [ "someregexp" ] # or regexp: "someregexp"
      !do-not-allow-inherit-overwrite exclude:
        ids: [ 13, 9 ]
        names: [ "name4", "name5" ]
        regexp: [ "someregexp" ]

### alternative #3 combo #1 and #2 but with includes list instead of include:

namespaces:
  !do-not-allow-inherit-overwrite groups:
    
    “description/name for some rules”:
      includes: [ 213, 99, “name1", "name2", “/<PCRE2>/” ]
      excludes: [ 1, 2, “nameX", "nameY", “/<PCRE2>/” ]
    # possibly
      includes-ids: [ 213, 99]
      includes-names: [ “name1", "name2" ]
      includes-regexp: [ “/<PCRE2>/” ]    # possibly [ “/<PCRE2>/”, “/<PCRE2>/” ]
```

