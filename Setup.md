In this article you'll learn everything you need to run the website on your local computer. The audience of this article is:

- Content maintainers of the website.
- Developers that are unfamiliar with the setup of the website.

Therefore this article is split into a section for content maintainers and a section for developers. 

# Content maintainers

This section is intentionally simplified. It provides additional context at various stages. If you're just interested in creating content such as a news item then this section provides all the tooling you need to get started.

If you have not done so yet then [sign up](https://github.com/signup) for an account for GitHub. You'll need this later in the process.

## Windows

### Tooling

The following tooling is necessary to interact with GitHub:

- [Git](https://git-scm.com/): Git is a version control system.
- [GitHub Desktop](https://desktop.github.com/download/): GitHub Desktop provides a user-friendly interface to interact with GitHub through Git.

The following tooling is necessary to build the website:

- [Jekyll](https://jekyllrb.com/docs/installation/windows/): Jekyll is a static site generator. It is used to generate the website based on our content and configuration.
- - [Ruby](https://rubyinstaller.org/downloads/): Ruby is the programming language that Jekyll is built in. We need it in order to run Jekyll.
- - [Bundler](https://bundler.io/): Bundler is a package manager for Ruby. A package manager is in some fashion similar to the map or mod vault of FAForever. It helps us with managing dependencies.

The link to Jekyll provides various instructions on how to install Jekyll via Ruby. Once Ruby is installed you can open the command line. You can do via the windows key and then typing `command prompt`. You can then install Jekyll and Bundler by typing:

```
gem install jekyll bundler
```

Close all command prompts, then open a new command prompt. This refreshes the environment variables for the command prompt. To verify that the installations all worked you can run the following prompts:

```
git -v
ruby -v
bundler -v
jekyll -v
```

If they all respond with a version number then you're good to proceed.

### Running the website



## Linux

I have no computer running a Linux distribution at the moment. If you do and you're interested in writing this section then please let us know by creating a GitHub issue.

# Developers

## Windows

### Tooling

## Linux

I have no computer running a Linux distribution at the moment. If you do and you're interested in writing this section then please let us know by creating a GitHub issue.