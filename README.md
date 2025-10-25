# K8s Admin Toolkit

Portable Kubernetes admin environment powered by Flox.

## Features

- **Essential K8s Tools**: kubectl, k9s, helm, stern, kubectx
- **Interactive Bootstrap**: Wizard-driven kubeconfig setup
- **Git-Based Config Distribution**: Clone kubeconfig from private repos
- **Multi-Cluster Support**: Environment-isolated configurations
- **SSH & HTTPS Auth**: Works with your existing git credentials

## Quick Start

```bash
# Clone and activate
flox pull --copy <your-username>/k8s-toolkit
cd k8s-toolkit
flox activate

# First-time setup (runs automatically)
bootstrap
```

## Usage

### Bootstrap Wizard

The environment automatically runs the bootstrap wizard on first activation if no kubeconfig is found.

**Kubeconfig Sources:**
1. **Clone from git repo** - Clone from private repo (recommended for teams)
2. **Copy existing file** - Use any local kubeconfig file
3. **Use ~/.kube/config** - Copy your system default

### Available Commands

```bash
bootstrap    # Run setup wizard (re-configure)
refresh      # Re-pull kubeconfig from source
info         # Show cluster info and available tools
```

### Tools Included

- `kubectl` - Kubernetes CLI
- `k9s` - Terminal UI for Kubernetes
- `helm` - Kubernetes package manager
- `stern` - Multi-pod log tailing
- `kubectx` - Fast context switching
- `jq`, `yq` - JSON/YAML processing
- `gum` - Interactive prompts

## How It Works

### Environment Isolation

Each Flox environment has its own kubeconfig at `$FLOX_ENV_CACHE/kubeconfig`. This means:
- Multiple projects can use different clusters
- No risk of overwriting `~/.kube/config`
- Configs are environment-specific, not system-wide

### Git-Based Distribution

When you choose "Clone from git repo":
1. Wizard clones the repo to a temp directory
2. Copies the kubeconfig to `$FLOX_ENV_CACHE/kubeconfig`
3. Saves repo info to `$FLOX_ENV_CACHE/k8s_config.sh`
4. Future `refresh` commands re-pull from the same repo

**Example git repo structure:**
```
my-k8s-configs/
├── kubeconfig              # Default path
├── clusters/
│   ├── prod.yaml
│   ├── staging.yaml
│   └── dev.yaml
└── README.md
```

### Authentication

Git authentication uses your system configuration:
- **SSH**: Uses `~/.ssh/` keys and SSH agent
- **HTTPS**: Uses git credential helpers (tokens, OAuth)
- **GitHub/GitLab**: Personal access tokens work seamlessly

## Examples

### Team Workflow

```bash
# Team lead sets up configs repo
git clone git@github.com:company/k8s-configs.git

# Team members use the toolkit
flox pull --copy company/k8s-toolkit
flox activate
# Wizard prompts for: git@github.com:company/k8s-configs.git
# Path: clusters/prod.yaml

# Later, refresh to get updated configs
refresh
```

### Multiple Clusters

```bash
# Project A (production cluster)
cd ~/projects/app-prod
flox activate
bootstrap  # Select prod kubeconfig
kubectl get nodes

# Project B (staging cluster)
cd ~/projects/app-staging
flox activate
bootstrap  # Select staging kubeconfig
kubectl get nodes
```

## Configuration

The bootstrap wizard saves configuration to `$FLOX_ENV_CACHE/k8s_config.sh`:

```bash
KUBECONFIG_SOURCE="git"
KUBECONFIG_GIT_REPO="git@github.com:org/k8s-configs.git"
KUBECONFIG_GIT_PATH="clusters/prod.yaml"
KUBECONFIG_GIT_BRANCH="main"
```

## Troubleshooting

### Reset Configuration

```bash
rm -rf $FLOX_ENV_CACHE
flox activate  # Re-runs bootstrap wizard
```

### Check Current Config

```bash
flox activate
echo $KUBECONFIG
cat $KUBECONFIG
```

### Git Clone Issues

- **SSH auth fails**: Check `ssh -T git@github.com`
- **HTTPS prompts**: Configure git credential helper
- **Private repo access**: Verify SSH keys or personal access token

## Contributing

Built with the Flox environment manager. See `FLOX.md` for development patterns.

## License

MIT
