# Forge Jira Action Validator — Block Issue Type Conversion

## Overview

A Forge app that uses the `jira:actionValidator` module to prevent users from converting Jira issues between subtask and non-subtask issue types. When a user attempts to change an issue's type via the issue view, a Jira expression evaluates the request and blocks any conversion that would cross the subtask boundary (e.g., converting a Story into a Sub-task, or a Sub-task into a Bug).

## What are Action Validators?

[Action validators](https://developer.atlassian.com/platform/forge/manifest-reference/modules/jira-action-validator/) are a Forge module type (`jira:actionValidator`) that let you define custom validation logic for specific Jira actions. They are currently a **Preview** feature in Forge.

Unlike traditional Forge modules that require JavaScript resolver functions, all validation logic lives in the `manifest.yml` file as a [Jira expression](https://developer.atlassian.com/cloud/jira/platform/jira-expressions/). This means:

### How it works

1. A user attempts to change an issue's type in Jira.
2. Jira evaluates the `expression` defined in the `jira:actionValidator` module in `manifest.yml`.
3. Jira compares the current issue type with the proposed updated issue type.
3. If (a) both types are subtask types or (b) both types are non-subtask types the expression returns `true`, and the the action is **allowed**.
4. If a subtask type is being converted into a non-subtask type (or vice versa) the expression returns `false`, the action is **blocked** and the `errorMessage` is shown to the user.

## Requirements

- [Set up Forge](https://developer.atlassian.com/platform/forge/set-up-forge/) — install the Forge CLI and connect your Atlassian account.
- A Jira Cloud site to install and test the app.

## Quick start

1. **Update the subtask type IDs** in `manifest.yml` to match your Jira site. Replace the values in the `subtaskTypes` array with the IDs of your site's subtask issue types. **Note:** If you add further subtask types in the future, you will need to update the `subtaskTypes` array to match. You can fetch issue type IDs via the Jira REST API: `GET /rest/api/3/issuetype`.

2. **Register your own copy of the Forge app**:

   ```sh
   forge register
   ```

3. **Deploy the app:**

   ```sh
   forge deploy
   ```

4. **Install the app on your Jira site:**

   ```sh
   forge install
   ```

5. **Test it** by navigating to a Jira issue and attempting to change its type from a non-subtask to a subtask type (or vice versa). You should see the error message: _"You can not convert between subtask and non-subtask types."_

### Notes

- Use `forge deploy` to persist changes to the manifest.
- Use `forge install` to install the app on a new site.
- Once the app is installed on a site, the site picks up new deployed changes automatically — you do not need to rerun `forge install`.

## Customization

### Identifying subtask issue types

Edit the `subtaskTypes` array in `manifest.yml` to include the issue type IDs you want to classify as subtask types. All other types are implicitly treated as non-subtask types.

### Changing the error message

Edit the `errorMessage` property in `manifest.yml` to customize the message shown to users when the action is blocked.

### Adapting the expression

You can modify the `expression` to implement different validation rules. For example, you could:

- Restrict type changes to specific projects using `project.key`
- Allow only certain users or groups to perform type changes using `user`
- Block specific type-to-type conversions rather than category-based rules

See the [Jira expressions type reference](https://developer.atlassian.com/cloud/jira/platform/jira-expressions-type-reference/) for the full set of available context variables and types.

## Project structure

```
├── manifest.yml          # Forge app manifest — contains the entire app logic
├── README.md             # This file
├── LICENSE               # Apache 2.0 license
├── CONTRIBUTING.md       # Contribution guidelines
└── CODE_OF_CONDUCT.md    # Contributor code of conduct
```

## Contributing

Pull requests, issues, and comments are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request.

## License

Copyright (c) 2025 Atlassian US., Inc.

Licensed under the Apache License, Version 2.0 — see the [LICENSE](LICENSE) file for details.

## Support

See [Get help](https://developer.atlassian.com/platform/forge/get-help/) for how to get help and provide feedback.
