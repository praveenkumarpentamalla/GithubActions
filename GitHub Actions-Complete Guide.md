# GitHub Actions: Complete Guide

## Introduction to GitHub Actions

GitHub Actions is a continuous integration and continuous delivery (CI/CD) platform that allows you to automate your build, test, and deployment pipeline. It enables you to create workflows that build and test every pull request to your repository or deploy merged pull requests to production.

### Key Concepts

1. **Workflows**: Automated processes that you set up in your repository
2. **Events**: Specific activities that trigger a workflow run
3. **Jobs**: Sets of steps that execute on the same runner
4. **Steps**: Individual tasks that can run commands or actions
5. **Actions**: Standalone commands that are combined into steps
6. **Runners**: Servers that run your workflows when triggered

## GitHub Actions Components

### 1. Workflows

Workflows are YAML files that define automated processes in your repository. They are stored in the `.github/workflows` directory.

**Example workflow structure**:
```yaml
name: CI Pipeline

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - name: Run a one-line script
      run: echo "Hello, world!"
```

### 2. Events

Events are specific activities that trigger workflow runs. Common events include:
- `push`: Code is pushed to a branch
- `pull_request`: A pull request is created or updated
- `schedule`: Scheduled using cron syntax
- `workflow_dispatch`: Manually triggered from GitHub UI

**Example event configuration**:
```yaml
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 0 * * *'
```

### 3. Jobs

Jobs are sets of steps that execute on the same runner. Each job runs in its own virtual environment.

**Job properties**:
- `runs-on`: The type of machine to run the job on
- `needs`: Job dependencies
- `steps`: The sequence of tasks to execute
- `env`: Environment variables for the job

### 4. Steps

Steps are individual tasks that can run commands or actions. Each step runs in its own process in the runner environment.

**Step types**:
- `uses`: Runs an action
- `run`: Executes a shell command
- `name`: Display name for the step
- `env`: Environment variables for the step

### 5. Actions

Actions are standalone commands that are combined into steps to create a job. You can:
- Use pre-built actions from GitHub Marketplace
- Create your own actions
- Use community actions

**Common actions**:
- `actions/checkout@v2`: Checks out your repository
- `actions/setup-node@v1`: Sets up Node.js environment
- `docker/login-action@v1`: Logs in to Docker registry

### 6. Runners

Runners are the machines that execute jobs in a workflow. GitHub provides:
- **GitHub-hosted runners**: Pre-configured virtual environments
- **Self-hosted runners**: Your own machines registered with GitHub

## Creating a GitHub Actions Workflow

### Basic Workflow Example

```yaml
name: CI Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v2
      
    - name: Setup Node.js
      uses: actions/setup-node@v1
      with:
        node-version: '14.x'
        
    - name: Install dependencies
      run: npm install
      
    - name: Run tests
      run: npm test
      
    - name: Build project
      run: npm run build
```

### Advanced Workflow Example

```yaml
name: Docker Build and Push

on:
  push:
    branches:
      - main
    tags:
      - 'v*'

env:
  IMAGE_NAME: my-app
  REGISTRY: ghcr.io
  REGISTRY_USER: ${{ github.actor }}
  REGISTRY_TOKEN: ${{ secrets.GITHUB_TOKEN }}

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v2
      
    - name: Login to GitHub Container Registry
      uses: docker/login-action@v1
      with:
        registry: ${{ env.REGISTRY }}
        username: ${{ env.REGISTRY_USER }}
        password: ${{ env.REGISTRY_TOKEN }}
        
    - name: Extract metadata for Docker
      id: meta
      uses: docker/metadata-action@v3
      with:
        images: ${{ env.REGISTRY }}/${{ github.repository_owner }}/${{ env.IMAGE_NAME }}
        
    - name: Build and push Docker image
      uses: docker/build-push-action@v2
      with:
        context: .
        push: true
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
```

## GitHub Actions Best Practices

### 1. Workflow Organization

- Keep workflows focused on specific tasks
- Use separate workflows for CI and CD
- Group related jobs in a single workflow when they share artifacts

### 2. Security Practices

- Never store secrets in plain text - use GitHub Secrets
- Limit permissions with `permissions` key
- Pin actions to full length commit SHA for critical workflows

### 3. Performance Optimization

- Use the `cache` action to cache dependencies
- Run jobs in parallel when possible
- Use matrix builds for testing across multiple versions

### 4. Maintainability

- Add comments to explain complex workflows
- Use descriptive names for jobs and steps
- Reuse workflows with workflow calls

### 5. Error Handling

- Use `continue-on-error` for non-critical steps
- Set job timeouts with `timeout-minutes`
- Configure failure notifications

## Advanced GitHub Actions Features

### 1. Matrix Builds

Run jobs with different combinations of values:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node: [12, 14, 16]
    steps:
    - uses: actions/checkout@v2
    - uses: actions/setup-node@v1
      with:
        node-version: ${{ matrix.node }}
    - run: npm test
```

### 2. Caching Dependencies

```yaml
steps:
- uses: actions/checkout@v2
- uses: actions/cache@v2
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-node-
- run: npm install
```

### 3. Reusable Workflows

**Calling workflow**:
```yaml
jobs:
  call-workflow:
    uses: ./.github/workflows/reusable.yml
    with:
      node-version: 14
    secrets:
      npm-token: ${{ secrets.NPM_TOKEN }}
```

**Reusable workflow (reusable.yml)**:
```yaml
on:
  workflow_call:
    inputs:
      node-version:
        required: true
        type: string
    secrets:
      npm-token:
        required: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - uses: actions/setup-node@v1
      with:
        node-version: ${{ inputs.node-version }}
    - run: npm install
      env:
        NPM_TOKEN: ${{ secrets.npm-token }}
```

### 4. Environment Protection Rules

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
    - run: echo "Deploying to production"
```

### 5. Self-Hosted Runners

```yaml
jobs:
  build:
    runs-on: self-hosted
    steps:
    - uses: actions/checkout@v2
```

## Common GitHub Actions Use Cases

### 1. Continuous Integration (CI)

```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - run: npm install
    - run: npm test
```

### 2. Continuous Deployment (CD)

```yaml
name: CD

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - uses: azure/login@v1
      with:
        creds: ${{ secrets.AZURE_CREDENTIALS }}
    - run: az webapp deploy --name myapp --slot production
```

### 3. Docker Build and Push

```yaml
name: Docker Build

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - run: docker build -t my-image .
    - run: docker login -u ${{ secrets.DOCKER_USERNAME }} -p ${{ secrets.DOCKER_PASSWORD }}
    - run: docker push my-image
```

### 4. Scheduled Jobs

```yaml
name: Nightly Backup

on:
  schedule:
    - cron: '0 3 * * *'

jobs:
  backup:
    runs-on: ubuntu-latest
    steps:
    - run: ./backup-script.sh
```

### 5. Multi-Platform Builds

```yaml
jobs:
  build:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
    - uses: actions/checkout@v2
    - run: npm install
    - run: npm test
```

## GitHub Actions vs Other CI/CD Tools

| Feature            | GitHub Actions | Jenkins | GitLab CI | CircleCI |
|--------------------|----------------|---------|-----------|----------|
| Configuration      | YAML in repo   | Groovy  | YAML      | YAML     |
| Hosting            | Cloud/Self-host| Self    | Cloud/Self| Cloud    |
| Pricing            | Free for public| Free    | Free tier | Free tier|
| Integration        | GitHub native  | Plugins | GitLab    | Multiple |
| Parallelism        | Yes            | Yes     | Yes       | Yes      |
| Container support  | Yes            | Yes     | Yes       | Yes      |

## Troubleshooting GitHub Actions

### Common Issues and Solutions

1. **Workflow not triggering**:
   - Check the `on` conditions in your workflow
   - Verify the branch names match exactly
   - Ensure the workflow file is in `.github/workflows`

2. **Permission errors**:
   - Add required permissions to the workflow
   - Check if secrets are properly configured
   - Verify repository access

3. **Dependency caching problems**:
   - Clear cache by changing the cache key
   - Verify the cache path is correct
   - Check for file changes that affect the cache key

4. **Timeout issues**:
   - Increase job timeout with `timeout-minutes`
   - Optimize long-running steps
   - Split jobs into smaller units

5. **Environment variable problems**:
   - Verify variable names are correct
   - Check scope of variables (job, step, etc.)
   - Ensure secrets are properly referenced

### Debugging Techniques

1. **Add debug steps**:
   ```yaml
   - name: Debug info
     run: |
       echo "Branch: ${{ github.ref }}"
       echo "Event: ${{ github.event_name }}"
   ```

2. **Enable step debug logging**:
   - Create secret named `ACTIONS_STEP_DEBUG` with value `true`

3. **Check workflow logs**:
   - View detailed logs in GitHub UI
   - Download logs for offline analysis

4. **Re-run failed jobs**:
   - Use "Re-run jobs" button in GitHub UI
   - Re-run with debug logging enabled

## GitHub Actions Ecosystem

### 1. GitHub Marketplace

The GitHub Marketplace contains thousands of pre-built actions for common tasks:
- Language setup (Node.js, Python, Java, etc.)
- Cloud provider integrations (AWS, Azure, GCP)
- Testing frameworks
- Deployment tools
- Security scanners

### 2. Creating Custom Actions

You can create your own actions in:
- JavaScript (using @actions/core package)
- Docker containers
- Composite actions (combining shell commands)

**JavaScript action example**:
```javascript
const core = require('@actions/core');

try {
  const name = core.getInput('name');
  console.log(`Hello, ${name}!`);
  core.setOutput('greeting', `Hello, ${name}!`);
} catch (error) {
  core.setFailed(error.message);
}
```

### 3. Community Resources

- Official GitHub Actions documentation
- GitHub Skills courses
- Community forums and discussions
- Open source workflow examples

## Future of GitHub Actions

GitHub continues to enhance Actions with new features:
- Improved UI for workflow visualization
- More powerful expressions and functions
- Enhanced security features
- Better integration with other GitHub features
- Performance improvements for faster execution

## Conclusion

GitHub Actions provides a powerful, flexible platform for automating your software workflows directly within your GitHub repository. By understanding its components, best practices, and advanced features, you can create efficient CI/CD pipelines that improve your development process and software quality.

Whether you're building simple test workflows or complex deployment pipelines, GitHub Actions offers the tools you need to automate your software development lifecycle with tight integration to the GitHub platform.
