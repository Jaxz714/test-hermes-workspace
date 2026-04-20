# test-hermes-workspace

**测试仓库 - 用于 AI Agent 工作流测试**

This is a test workspace for AI Agent workflow testing, including:
- GitHub CLI integration
- Automatic commit and snapshot features
- Version control and rollback
- CI/CD pipeline testing

## Features

- Automatic commit and snapshot creation
- Version tagging with timestamps
- Safe rollback capability
- GitHub Actions CI/CD

## Usage

### Initial Setup
```bash
git init
git add .
git commit -m "Initial commit"
git push -u origin main
```

### Create Snapshot
```bash
~/.hermes/github/snapshot.sh
```

### Connect to GitHub
```bash
~/.hermes/github/connect.sh
```

## License
MIT
