This is not the only way to set up a system. This is just "a" way to do it on an Ubuntu machine. It's the simplest method I've found without needing to add anything extra like conflicting versions and path declarations in your user profile (`~/.bashrc`) needed to run properly. [SDK](https://sdkman.io) seems to do a great job at making this work with no effort. It's like Mac's Package Manager [brew 🍺](https://brew.sh) 

```bash
# Install SDK as a package manager
curl -s "https://get.sdkman.io" | bash

# Install Gradle
sdk install gradle 6.3

# Install java
sdk install java 18.0.2-oracle

```