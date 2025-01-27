In this article you'll learn everything you need to run the website on your local computer. The audience of this article are content maintainers of the website. However, developers that are unfamiliar with the setup of the website may find this article useful too.

# For content maintainers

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

### Retrieving the source of the website

In this section we'll download the source files to disk. You'll need a GitHub account for this section. Make sure that you are logged into your account.

#### Forking the repository

Navigate to the [repository](https://github.com/FAForever/website-news) on GitHub. Fork the repository by clicking the fork button. It is to the right of the title of the repository. Throughout the forking process the default properties should suffice. 

By forking the repository we create a playing ground where we can do whatever with no consequences to the actual repository. After the forking process is complete you should end up in the forked repository. You can confirm this by looking at the title of the page. Just below the title it should state it is forked, with a reference to the original repository.

#### Cloning the repository



# For developers

This section is in addition of everything that is mentioned in the section for content maintainers.

## Windows

### Tooling

The following tooling is necessary to install additional tooling:

- [Node](https://nodejs.org/en/download/): Node is a package manager for (primarily) JavaScript libraries.

Make sure to install the node packages via `node install`. You can now use the scripts defined in the `package.json` to simplify some of the workflow. 

# FAQ

## What about Linux?

Everything I mentioned should work on Linux just fine. Linux users tend to be power users that like to fight with the entire world at once. Therefore I assume you have the ability to translate the windows instructions to something that works on Linux.

## What about MacOS?

What about it? You get what you paid for mate.