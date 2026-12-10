# Security Policy


## Supported Versions

Only the latest major version of a project receives security fixes. A fix is released as a new version of the package. Older major versions are not patched.


## Reporting a Vulnerability

Do not open a public issue, discussion, or pull request for a vulnerability.

Report it privately through GitHub: on the repository's **Security** tab choose **Report a vulnerability**.

If the repository has no **Report a vulnerability** button, open an issue asking for a private way to report a vulnerability. Do not include any details of the vulnerability in that issue.

Include:

 * The affected versions.
 * A minimal reproduction, with the result expected and the result returned. A failing test is ideal.
 * The impact: what a caller can read or do that they should not.


## What Counts as a Vulnerability

A flaw in the project itself that lets someone read, change, or disrupt something they should not be able to.

The following are not vulnerabilities in the project:

 * Problems in an application's own code or configuration.
 * Behavior the project's documentation describes as a known limit.
 * Vulnerabilities in dependencies. Report those to their projects.


## What Happens Next

Reports are handled by the maintainer as time allows, so there is no fixed response time. A confirmed issue is fixed privately, then published as a GitHub security advisory, with a CVE where warranted. The reporter is credited unless they ask not to be.
