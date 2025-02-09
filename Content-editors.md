In this article you'll learn everything you need to add content to the news website. This includes the creation of news items. If you have not setup the development environment yet then you can do so by first going through the [setup article](./setup).

# Code Editor

If you're unfamiliar with programming in general then I recommend you to use [Visual Studio code](https://code.visualstudio.com/). This editor provides us with everything that we need to make changes in a reliable fashion. For the remainder of this article we assume that you use Visual Studio Code.

# Creating of...

Open up Visual Studio Code. In the _Menu Bar_ at the top, navigate to `File -> Open Folder`. Select the `src` (abbreviation for `source`) folder of the repository that you cloned in the setup article. This folder and all subfolders represent the source code of the website. 

Open the _Explorer Tab_ in the _Primary Side Bar_ on the left. You should be in this tab by default. You're now ready to proceed.

## Images

Images are in general [static assets](https://cloudinary.com/glossary/static-assets). Therefore we can find all existing images in the `assets` folder. In the _Explorer_ navigate to `assets/images/<year>` where `<year>` is the current year. If this years folder does not exist then create it. This is where you can store your images. You can add an image by drag-and-dropping the image into the folder of the explorer.

- 1) Format should be `png`. A lossless format that can be previewed in GitHub. This makes it easier to review changes for maintainers.
- 2) Aspect ratio should be `16:9`. The website expects all images to have this ratio.
- 3) Resolution should be either `1920x1080` or `960x540`. The website expects all images to be at least `960x540`, but no larger than `1920x1080`. 

And in general, the content of the image should:

- 1) The content should have no to little text baked into it. 
- 2) The content should have no no icons in it that represent a category of some kind.

It should really just be an image. The reason is simple - if we want text then it should be in the HTML. When it is in the HTML it allows people with accessibility tools to also understand the content.

## News items

All the news items are in the `_posts/<year>` folder. All posts are [Markdown](https://www.markdownguide.org/) files with additional [Front Matter](https://jekyllrb.com/docs/front-matter/). The front matter allows us to configure the post. The Markdown is used to format the post. See also the corresponding [Cheat sheet](https://www.markdownguide.org/cheat-sheet/) to understand the basic syntax of Markdown.

To create a new news item you can create a new file inside the `_posts/<year>` folder. You can also copy another file to have an idea of all the existing fields. The currently supported front matter fields are:

```markdown
---
layout: post                        # values: post
title: Summer tourney 2024          # 
date: 2025-01-12 12:00:00 +0100     # format: YYYY-MM-DD HH:mm:ss +0100 
categories: tournament              # values: tournament / development / guide / community
type: regular                       # values: regular / featured
priority: 600                       # priority in the news hub

redirectURL: https://forum.faforever.com/category/1/announcements       # URL that the news item points to

image:
    path: assets/images/2025/uef-base.png                       # path to thumbnail
    alt: A UEF base right before a strategic missile explodes.  # description of the thumbnail

event:                                  # only applies to news items with a date, like a meeting or a tournament
    dtstart: 2025-01-12 09:00:00 +0100  # format: YYYY-MM-DD HH:mm:ss +0100 
    dtend: 2025-01-12 16:00:00 +0100    # format: YYYY-MM-DD HH:mm:ss +0100 
---
```

# Testing locally

This is covered in the [Setup guide](./setup#running-the-website). Make sure to refresh your page. Creating a new post should immediately create a new item in the news feed.

# Upload 

Create a new branch in Git. Stage and commit your changes, this should only contain a news item and an image. Push the branch to your fork on GitHub. In GitHub, create a pull request to the upstream repository. Other maintainers and/or content maintainers can proceed to merge the pull request.

# Deployment

To deploy changes you can push the commits to `deploy/gh-pages` branch on the upstream repository. Any pushed commit will automatically generate a build.

## Notes

- There is currently a limit of one Featured post at a time, using this featured tag without removing the other featured post will cause your post to not appear.
- The filename of the post you are making must follow the format the other files outline (yyyy-mm-dd-postname-md)
