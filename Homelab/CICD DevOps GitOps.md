```table-of-contents
```
# GitHub Actions
- **Workflows:** configurable, automated process. that will run 1 or more **"Jobs"**
	- can be triggered on action (e.g. pull request or issue created)
	- defined by **YAML** in the . `github/workflows` directory in a repo
	- a repo can have *multiple* workflows, each of which can perform a diff set of tasks, such as:
		- Building and testing pull requests
		- Deploying your application every time a release is created
		- Adding a label whenever a new issue is opened
		*(You can reference a workflow w/in another workflow...)*

- **Workflow "Jobs":** <font color="#ffff00">defined as a "sequence of steps" w/in a workflow</font>
	- run in sequential order OR parallel
	- each **Job** run inside its own **VM "Runner"**, or inside a **container**
	- has 1 or more **steps** that either ***run a script that you define*** or ***run an action***
		- *action -> a reusable extension that can simplify your workflow*
		- can run steps in parallel
			- beneficial for long running jobs

	- you can use a **"matrix"** to run the same job MULTIPLE times,
		- each w/ a diff combination of variables- like OS'es or lang versions

- **Events:** specific activity in repo that triggers a "workflow run."
- Ex:
	- pull request, open issue, push or commit to repo, or *scheduled run*
		- *scheduled run can happen via posting to a REST API or manually*

- **Actions:** pre-defined, reusable set of jobs or code that performs specific tasks w/in a workflow
	- **Goal:** <font color="#ffff00">REDUCES amount of repetitive code you write in your workflow files.</font>
	- Can perform tasks such as:
		- Pulling your Git repo from GitHub
		- Setting up the correct **toolchain** for your build environment
			- *toolchain ->* 
		- Setting up authentication to your cloud provider

	- You can write your own actions or find actions to use in your workflows int he GitHub Marketplace

- **Runners:**
	- a **runner** is a <font color="#ffff00">server that runs your workflows</font> when they're triggered. 
		- it can be in a separate container than other deployed container apps
		- it communicates over the network if it needs to deploy new code or interact with another container
			- if in the same host, then it communicates via Docker's internal network switching
	- Each runner can *run a single job at a time*
	- GitHub provides its own hosted Ubuntu Linux, Microsoft Windows, and macOS runners to run your workflows.
		- these runners are **managed by GitHub**
	- Each workflow run executes in a fresh, newly-provisioned VM

	- **GitHub-hosted runners:** (Permanent Inbound Port)
		- no setup or maintenance required
		- pay for usage based on minutes
		- limited customization options for environment

		- operate in the *Public Internet*, so they can **have trouble accessing private internal network**, servers, or services that are protected by your router or firewall. 

	- **Self-hosted runners:** (Temporary Outbound Port)
		- can be more cost-effective if you have consistent, high usage

		- reside in your own network: can directly access internal servers, databases, and other resources w/o being blocked by external firewalls or routers
		- Crucial for:
			- deploying to internal environments: Pushing updates to servers or services that are not exposed to the public internet
			- interacting w/ internal APIs for services
			- running integration tests against internal staging or development environments

		- initiates the outward connection to GitHub by <font color="#ffff00">"polling" your repo</font>
			- this avoids the need to open inbound ports on your firewall, which enhances security
			- communication secured by authN tokens and HTTPS

# Docker

## Dockerfile
- text-based file w/ no extension, containing a script of instructions
- Docker uses this script to build a container image
- `FROM` -> defines a new 