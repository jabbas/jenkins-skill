---
name: jenkins
description: Use when interacting with Jenkins — triggering builds, reading console output, managing jobs, nodes, plugins, credentials, views, or running Groovy scripts via the Jenkins CLI.
---

# jenkins

## Overview

Interact with Jenkins via the Jenkins CLI over SSH.

**Connection:** `ssh -F <skill-dir>/ssh_config jenkins <command>`

All commands use a skill-local SSH config file — no changes to `~/.ssh/config` needed.

> `ssh jenkins *` is pre-approved in `opencode.json` — no confirmation prompt needed.

## Configuration

Connection settings live in `ssh_config` in this skill's directory.
Copy `references/ssh_config.example` to `ssh_config` and fill in your values:

```bash
cp references/ssh_config.example ssh_config
# then edit ssh_config with your HostName, Port, and User
```

**To find the skill directory:**
```bash
ls ~/.config/opencode/my-skills/jenkins/ssh_config
```

**To run commands**, always pass `-F` with the skill's ssh_config:
```bash
ssh -F ~/.config/opencode/my-skills/jenkins/ssh_config jenkins <command>
```

**Verify connectivity:**
```bash
ssh -F ~/.config/opencode/my-skills/jenkins/ssh_config jenkins who-am-i
```

### If `ssh_config` is missing or unconfigured

Ask the user for:
- Jenkins hostname or IP
- SSH port (default: `2222`)
- Username

Then create/update `~/.config/opencode/my-skills/jenkins/ssh_config` with those values.

## When to Use

- User asks to build, trigger, or run a Jenkins job
- User wants to see build logs or console output
- User asks about build status or history
- User wants to manage jobs, nodes, views, plugins, or credentials
- User wants to run a Groovy script on Jenkins
- User asks about Jenkins version, queue, or configuration

## Core Pattern

```
1. Confirm connectivity (who-am-i) if first command in session
2. Read before write — get-job/get-node before update-job/update-node
3. Run the command
4. If build triggered, offer to tail console output
```

## Command Reference

### Builds & Jobs

| Command | Args | Description |
|---|---|---|
| `build` | `<job> [-s] [-w]` | Trigger build; `-s` streams output, `-w` waits |
| `console` | `<job> [build#]` | Retrieve console output (default: last build) |
| `stop-builds` | `<job>` | Stop all running builds for a job |
| `delete-builds` | `<job> <range>` | Delete build records (e.g. `1-10`) |
| `keep-build` | `<job> <build#>` | Mark build to keep forever |
| `list-changes` | `<job> [build#]` | Show changelog for build(s) |
| `set-build-description` | `<job> <build#> <desc>` | Set build description |
| `set-build-display-name` | `<job> <build#> <name>` | Set build display name |
| `replay-pipeline` | `<job> [build#] < Jenkinsfile` | Replay pipeline with edited script |
| `restart-from-stage` | `<job> <build#> <stage>` | Restart declarative pipeline from stage |

### Job Management

| Command | Args | Description |
|---|---|---|
| `list-jobs` | `[view]` | List all jobs (optionally in a view) |
| `get-job` | `<job>` | Dump job XML config to stdout |
| `create-job` | `<job> < config.xml` | Create job from XML |
| `update-job` | `<job> < config.xml` | Update job from XML |
| `copy-job` | `<src> <dst>` | Copy a job |
| `delete-job` | `<job>` | Delete a job |
| `enable-job` | `<job>` | Enable a job |
| `disable-job` | `<job>` | Disable a job |
| `reload-job` | `<job>` | Reload job from disk |
| `declarative-linter` | `< Jenkinsfile` | Validate a Declarative Jenkinsfile |

### Node Management

| Command | Args | Description |
|---|---|---|
| `get-node` | `<node>` | Dump node XML config |
| `create-node` | `<node> < config.xml` | Create node from XML |
| `update-node` | `<node> < config.xml` | Update node from XML |
| `delete-node` | `<node>` | Delete a node |
| `connect-node` | `<node>` | Reconnect to node |
| `disconnect-node` | `<node>` | Disconnect from node |
| `offline-node` | `<node> -m <message>` | Take node offline temporarily |
| `online-node` | `<node>` | Bring node back online |
| `wait-node-offline` | `<node>` | Wait until node goes offline |
| `wait-node-online` | `<node>` | Wait until node comes online |

### View Management

| Command | Args | Description |
|---|---|---|
| `get-view` | `<view>` | Dump view XML config |
| `create-view` | `<view> < config.xml` | Create view from XML |
| `update-view` | `<view> < config.xml` | Update view from XML |
| `delete-view` | `<view>` | Delete a view |
| `add-job-to-view` | `<view> <job>` | Add job to view |
| `remove-job-from-view` | `<view> <job>` | Remove job from view |

### Plugin Management

| Command | Args | Description |
|---|---|---|
| `list-plugins` | | List installed plugins with versions |
| `install-plugin` | `<id> [-deploy]` | Install plugin from update center |
| `enable-plugin` | `<id>` | Enable plugin (transitively) |
| `disable-plugin` | `<id>` | Disable plugin |

### Credentials Management

| Command | Args | Description |
|---|---|---|
| `list-credentials` | `<store>` | List credentials in a store |
| `list-credentials-as-xml` | `<store>` | Export credentials as XML (secrets redacted) |
| `get-credentials-as-xml` | `<store> <domain> <id>` | Get single credential as XML |
| `get-credentials-domain-as-xml` | `<store> <domain>` | Get credentials domain as XML |
| `create-credentials-by-xml` | `<store> <domain> < cred.xml` | Create credential from XML |
| `create-credentials-domain-by-xml` | `<store> < domain.xml` | Create credentials domain |
| `update-credentials-by-xml` | `<store> <domain> <id> < cred.xml` | Update credential from XML |
| `update-credentials-domain-by-xml` | `<store> <domain> < domain.xml` | Update credentials domain |
| `delete-credentials` | `<store> <domain> <id>` | Delete a credential |
| `delete-credentials-domain` | `<store> <domain>` | Delete credentials domain |
| `list-credentials-context-resolvers` | | List context resolvers |
| `list-credentials-providers` | | List credential providers |
| `import-credentials-as-xml` | `<store> < creds.xml` | Import credentials (set secrets first) |

### Groovy

| Command | Args | Description |
|---|---|---|
| `groovy` | `= < script.groovy` | Execute a Groovy script (use `=` for stdin) |
| `groovysh` | | Interactive Groovy shell |

### Configuration & System

| Command | Args | Description |
|---|---|---|
| `version` | | Show Jenkins version |
| `who-am-i` | | Show current user and permissions |
| `session-id` | | Show session ID (changes on restart) |
| `export-configuration` | | Export Jenkins config as YAML (JCasC) |
| `apply-configuration` | `< config.yaml` | Apply JCasC YAML configuration |
| `check-configuration` | `< config.yaml` | Validate JCasC YAML configuration |
| `reload-configuration` | | Reload all config from disk |
| `reload-jcasc-configuration` | | Reload JCasC YAML config |
| `clear-queue` | | Clear the build queue |
| `quiet-down` | | Quiet mode (no new builds) |
| `cancel-quiet-down` | | Cancel quiet mode |
| `restart` | | Restart Jenkins immediately |
| `safe-restart` | | Restart after current builds finish |
| `shutdown` | | Shut down Jenkins immediately |
| `safe-shutdown` | | Shutdown after current builds finish |
| `mail` | `< body.txt` | Send email via Jenkins |
| `help` | `[command]` | List commands or describe one |
