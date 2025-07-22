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

# Development and testing on localhost

These are mostly some notes on how to access the tool via a dockerized Moodle instance on localhost.  This is mostly used in development to verify deep linking and dynamic registration.

1. Set up [Moodle](https://hub.docker.com/r/bitnami/moodle)
1. Start the tool: `npm run dev` in `frontend`.
1. Register the tool as above using `http://localhost:8888/register` for the `Tool URL...`
2. Before activating, substitute `host.docker.internal` for `localhost` in the `Public keyset` field (e.g.) `http://host.docker.internal:8888/keys`
3. Enable it in the course settings.
4. You should be able to add this tool as an activity. 