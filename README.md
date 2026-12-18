# SuperNova

Claude Code and Antigravity in one window on Linux, with a task board, an editor beside the conversation, a Gemini chat and a phone app.

- **Needs:** a paid Claude plan (Pro or Max) and Claude Code. SuperNova helps you install Claude Code the first time it opens. Python 3.10 to 3.14. It downloads its packages while it installs and takes about 1 GB.
- **On SparkOS:** tick SuperNova in Spark Welcome, or install it from Spark Store.
- **Elsewhere (Fedora-like Linux):** download `nova-linux-<version>.tar.gz` and `SHA256SUMS.txt` from the [latest release](https://github.com/Wolklaw/nova-releases/releases/latest), then:

  ```
  sha256sum -c SHA256SUMS.txt
  tar -xzf nova-linux-<version>.tar.gz
  bash nova-<version>/install.sh --user
  ```

- **Updates:** SuperNova updates itself from the releases here, and uses a download only when its SHA-256 matches.
- **Before a release is published**, the Install test workflow here installs it on Fedora 45 as a normal user and runs its self-test.

The Windows version ended at 1.2.0. Its releases stay here.
