---
layout: post
title: "AWS SSO without the prompts"
date: 2026-12-28 06:00:00 -0000
categories: engineering aws
---

I have a little script that I run all the time to refresh my AWS credentials. Every run meant picking the same account and the same role from a menu, four times in a row.

### The problem

The script was a thin wrapper around `aws configure sso`, once per account:

```bash
aws configure sso --region eu-west-1 --profile dev
aws eks update-kubeconfig --name development --region eu-west-1 --profile dev --kubeconfig ~/.kube/dev.yaml
# ...and again for shared, prod and staging
```

`aws configure sso` is a setup wizard. For every profile it asks for the SSO session, the account, the role, the default region and the output format, even when all the answers are already in `~/.aws/config`.

Can it be told the answers up front? No. As of AWS CLI 2.44.8 it has no option for the account or the role, and the source code admits as much:

```python
# TODO: Add CLI parameters to skip prompted values, --start-url, etc.
```

### The solution

Stop running the wizard. Once a profile exists, only two things ever need to change, and each has its own command that asks no questions:

* **The token.** `aws sso login --sso-session my-session` opens the browser and fetches a new one. The token belongs to the *SSO session*, not the profile, so a single login covers every profile that shares the session.
* **The role.** `aws configure set sso_role_name <role> --profile <profile>` rewrites that one line in `~/.aws/config` and leaves the rest alone, comments included.

[The full script is in this gist](https://gist.github.com/cynici/c9844641dc28a47fb621b78a9720ca76). It logs in once, then for each profile it:

1. sets the role, either the default or the one you asked for,
2. calls `aws sts get-caller-identity` to prove that the role works, and puts the previous role back if it doesn't,
3. runs `aws eks update-kubeconfig` if the account has an EKS cluster.

### What `~/.aws/config` should look like

The script expects the profiles to exist already. They all point at one `[sso-session]` block, which is what makes the single login possible. The start URL and account IDs below are placeholders:

```ini
[sso-session my-session]
sso_start_url = https://d-xxxxxxxxxx.awsapps.com/start
sso_region = eu-west-1
sso_registration_scopes = sso:account:access

[profile dev]
region = eu-west-1
sso_session = my-session
sso_account_id = 111111111111
sso_role_name = AWSAdministratorAccess
#sso_role_name = AWSPowerUserAccess

[profile staging]
region = eu-west-1
sso_session = my-session
sso_account_id = 222222222222
sso_role_name = AWSAdministratorAccess

[profile prod]
region = eu-west-1
sso_session = my-session
sso_account_id = 333333333333
sso_role_name = AWSAdministratorAccess

[profile shared]
region = eu-west-1
sso_session = my-session
sso_account_id = 444444444444
sso_role_name = AWSAdministratorAccess
```

If you don't have a profile yet, this is the one time the wizard earns its keep: run `aws configure sso --profile dev` once, or write the block by hand.

### Install

Save the script as `~/.local/bin/aws-sso-config.sh`, make it executable, and make sure `~/.local/bin` is on your `PATH`:

```bash
chmod +x ~/.local/bin/aws-sso-config.sh
```

Then edit the settings near the top to match your own setup:

```bash
REGION=eu-west-1
SSO_SESSION=my-session
DEFAULT_ROLE=AWSAdministratorAccess
PROFILES=(dev shared prod staging)
```

The EKS cluster names are in the `cluster_for` function just below. A profile that isn't listed there simply skips the kubeconfig step.

### Usage

Default role everywhere:

```bash
aws-sso-config.sh
```

A different role for some profiles:

```bash
aws-sso-config.sh --prole dev:AWSPowerUserAccess --prole staging:ReadOnlyAccess
```

`--prole` is not a typo. It is *profile* plus *role*, named so that it can't be mistaken for the AWS CLI's own `--profile`.

The output shows which role each profile really ended up with:

```
----- dev: AWSPowerUserAccess
arn:aws:sts::111111111111:assumed-role/AWSReservedSSO_AWSPowerUserAccess_0123456789abcdef/me@example.com
Updated context arn:aws:eks:eu-west-1:111111111111:cluster/development in /Users/me/.kube/dev.yaml
----- shared: AWSAdministratorAccess
arn:aws:sts::444444444444:assumed-role/AWSReservedSSO_AWSAdministratorAccess_0123456789abcdef/me@example.com
```

Two things to know:

* **An override lasts until the next run.** Run the script without options and every profile goes back to the default role.
* **The browser opens every time.** `aws sso login` always fetches a new token, whereas `aws configure sso` reuses one that is still valid.

### Takeaways

* `aws configure sso` is for setting up a profile, not for refreshing it. Day to day, `aws sso login` is all you need.
* Put every profile on one `[sso-session]` and you log in once, not once per account.
* Administrator is a convenient default, not a safe one. If you can live with less, set `DEFAULT_ROLE` to a read-only role and use `--prole` for the days you need more.
