- [Prerequisites](#prerequisites)
  - [Install gpg](#install-gpg)
  - [Install git-crypt](#install-git-crypt)
- [New Codebloom Developer (Needs Access)](#new-codebloom-developer-needs-access)
  - [Generate a GPG Key Automatically](#generate-a-gpg-key-automatically)
- [Existing Codebloom Developer (Has Access)](#existing-codebloom-developer-has-access)
  - [Add New User to git-crypt](#add-new-user-to-git-crypt)

# Prerequisites

Please ensure that you install the following (homebrew is a recommendation but not a requirement):

1. Install `gpg`
```bash
brew install gpg
```

2. Install `git-crypt`
```bash
brew install git-crypt
```

# New Codebloom Developer (needs access)

If you don't have access to environment secrets yet, you need to generate a public GPG key and add it to your GitHub profile. If you know what you are doing, you can choose to do so manually. Else, Codebloom has a script you can run to do it for you instead. Please run:

```
just git-crypt-generate-key
```

and follow the instructions inside the script.

# Existing Codebloom Developer (has access)

Once the new developer has generated a key, please run:

```
just git-crypt-add-user
```

and follow the instructions inside the script.