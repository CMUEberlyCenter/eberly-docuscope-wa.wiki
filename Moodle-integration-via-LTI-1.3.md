# Integrating myProse into Moodle

The following are some instructions for how to add myProse activities to [Moodle](https://moodle.org/) via [LTI v1.3](https://www.imsglobal.org/spec/lti/v1p3).

## Requirements
* A running Moodle instance
* An instance of myProse running behind an https reverse proxy.

## Steps
1. As an administrator in your Moodle instance, navigate to `Site administration`>`Plugins`>`External tool`>`Manage tools`.
2. Enter the registration url of the myProse instance, for example `https://docuscope-sc.eberly.cmu.edu/register`, in the `Tool URL...` field and press the `Add LTI Advantage` button.
3. Activate the myProse tool.
4. For a course, navigate to `More`>`LTI External tools` and enable myProse.
5. Add a myProse as an activity and click on `Select content` to specify a writing type and which tool to launch.