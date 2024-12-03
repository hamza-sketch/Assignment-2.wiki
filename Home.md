Welcome to the Assignment-2 wiki!

### Eclipse JDT Language Server

The **Eclipse JDT Language Server** is a Java-specific implementation of the **Language Server Protocol (LSP)**, providing essential Java development features for editors that support LSP. 

---

### Key Features
- **Java Support**: From Java 1.8 to 22, including Maven and Gradle projects.
- **Code Editing**: Code completion, refactoring, syntax error reporting, and Javadoc hover.
- **Navigation**: Code navigation, type hierarchy, call hierarchy.
- **Formatting**: Code formatting, organize imports.
- **Semantic Features**: Semantic highlighting, code lens, and selection.
- **Annotation Processing**: Automatic for Maven projects.
  
---

### Requirements
- **Java Runtime**: Java 17 or higher required.
- **Configuration**: Platform-specific configuration for Linux, Windows, or macOS.

---

### Installation Options
1. **Download**: Pre-built releases (milestones/snapshots).
2. **Build from Source**: Clone and build using Maven.
3. **Editor Extensions**: For editors like VS Code, install the Java Extension Pack.

---

### Running the Server

#### Command Line:
Run the server from the terminal with the following command:

```bash
java -Declipse.application=org.eclipse.jdt.ls.core.id1 -jar ./plugins/org.eclipse.equinox.launcher.jar -configuration ./config_linux -data /path/to/data
```

#### With Python Wrapper:
Use the provided wrapper script for easier startup:

```bash
./org.eclipse.jdt.ls.product/target/repository/bin/jdtls -configuration ~/.cache/jdtls -data /path/to/data
```

---

### Managing Connections
Supports socket, standard streams, and named pipes for communication.

---

### Clients
Compatible with editors like:
- **VS Code** (`vscode-java`)
- **Neovim** (`nvim-jdtls`)
- **Eclipse IDE** (via JDT.LS plugin)
- **Atom** (`ide-java`)

---

### Feedback & Contributions
- **Issues**: Report bugs on [[GitHub Issues](https://github.com/eclipse/eclipse.jdt.ls/issues)](https://github.com/eclipse/eclipse.jdt.ls/issues).
- **Community**: Join the discussion on **Mattermost**.

---

### Summary
The **Eclipse JDT Language Server** enhances Java development with features like code completion, refactoring, and navigation, supporting Java 1.8 to 22 in various project setups (Maven, Gradle). It integrates with multiple editors and provides a streamlined experience via the LSP.
