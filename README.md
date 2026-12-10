# UserReason

UserReason shows short surveys inside your web app and collects the answers with context. This plugin lets Claude work with your UserReason account: read survey results and responses, check why a person does or does not get a survey, and draft, validate and publish surveys once you approve.

## What is in the plugin

- A skill that tells Claude when asking users is worth proposing, how to read results carefully and what needs your approval.
- The published [UserReason: Surveys connector](https://claude.ai/directory/userreason), which provides the account tools.

## How to use it

Ask Claude about your surveys, or select the UserReason skill. For account tasks, the UserReason: Surveys connector uses OAuth sign-in. When a requested task needs workspace access, Claude gives you a UserReason approval link. Review the workspace and permissions in the UserReason dashboard. You can narrow or revoke that access there at any time.

You need a UserReason account for account tasks. Live results come from sites using the UserReason SDK.

More example requests:

- "What reasons do people give for cancelling? Quote a few answers."
- "Draft a one-question survey for people who viewed pricing but did not upgrade. Save it as a draft."
- "Why does this user not get the onboarding survey?"

## What data it sends

For requested account tasks, Claude sends tool arguments to the UserReason connector. These can include workspace and site IDs, survey definitions, filters, and the user identifier supplied for an eligibility check. The connector can return survey responses and information about the people who answered. See the [UserReason privacy policy](https://userreason.com/privacy/) for data handling and retention.

## Support

[UserReason documentation](https://docs.userreason.com/agents/) and [UserReason support](https://userreason.com/support/).
