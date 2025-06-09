<!-- markdownlint-disable MD041 -->

## 🚀 What is STRUCT?

STRUCT is a powerful and flexible script designed to automate the creation of project structures based on YAML configurations. It is ideal for developers, DevOps engineers, and anyone who wants to automate boilerplate code, configuration files, documentation, and more.

## ✨ Key Features

- YAML Configuration: Define your project structure in a simple YAML file.
- Template Variables: Use placeholders and Jinja2 filters for dynamic content.
- Custom File Permissions: Set permissions directly from your YAML.
- Remote Content Fetching: Include content from remote files by URL.
- File Handling Strategies: Overwrite, skip, append, rename, or backup existing files.
- Dry Run: Preview actions before making changes.
- Configuration Validation: Ensure your YAML is valid before execution.
- Verbose Logging: Detailed logs for debugging and monitoring.

## 📦 Installation

### Using pip

```sh
pip install git+https://github.com/httpdss/struct.git
```

### Using Docker

```sh
docker run \
  -v $(pwd):/workdir \
  -u $(id -u):$(id -g) \
  ghcr.io/httpdss/struct:main generate \
  /workdir/example/structure.yaml \
  /workdir/example_output
```

See the Quick Start section for more details.

## 🏁 Quick Start

1. Create a YAML configuration file for your project structure.
2. Run STRUCT using pip or Docker to generate your project files and folders.

## 📝 Usage

- generate: Generate the project structure from YAML.
- validate: Validate your YAML configuration.
- info: Show script and dependency info.
- list: List available structs.

For help, run:

```sh
struct -h
```

## 📚 Documentation

- [YAML Configuration](YAML-Configuration)
- [YAML Schema](YAML-Schema)
- [GitHub Trigger Script](GitHub-Trigger-Script)
- [Development](Development)
- [Contributing](Contributing)
- [Known Issues](Known-Issues)

## 🤝 Contributing

See the Contributing page for guidelines.

## 🛡️ License

STRUCT is open source and available under the MIT License.
