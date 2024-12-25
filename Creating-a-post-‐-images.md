# Introduction

Every post must have an image. In a post this is called the `thumbnail`. The value of the `thumbnail` should be the file name that you want to use as an image. There are different type of posts:

- As a featured post. As found in the news hub.
- As a regular post. As found in the news hub.
- As a short post. As found in the archive.
- As an event post. As found in the news hub.

These type of posts have different requirements for the thumbnails:

- As a featured post uses an image with a ratio of 16:9 (full hd).
- As a regular post uses an image with a ratio of 16:9 (full hd).
- As a short post uses an image with a ratio of 1:1 (square).
- As an event post uses an image with a ratio of 1:1 (square) and no text.

When you add an image you need to add in three different versions of that image:

- An image with the text and an aspect ratio of 16:9 (full hd). This covers featured and regular posts.
- An image with the text and an aspect ratio of 1:1 (square). This covers short posts.
- An image without the text and an aspect ratio of 1:1 (square). This covers event posts.

The following resolutions are recommended:

- For an image with an aspect ratio of 16:9 (full HD) we recommend at least 1920x1080 pixels.
- For an image with an aspect ratio of 1:1 (square) we recommend at least 1024x1024 pixels.

## Technical references

> You do not need to read this section to understand how images work. This section exists for developers to lookup and understand the rationale of the current setup.

Just like posts have different requirements, so do users. To save bandwidth, users that navigate to the website via a phone may want thumbnails with a lower resolution. At the same time, a desktop user may want the full and intended experience. In the background we downscale the images 

- [Responsive images](https://developer.mozilla.org/en-US/docs/Web/HTML/Responsive_images#active_learning_implementing_your_own_responsive_images)
- [Jank-free page loading](https://blog.logrocket.com/jank-free-page-loading-with-media-aspect-ratios/)
- [Optimize Cumulative Layout Shift](https://web.dev/articles/optimize-cls?utm_source=lighthouse&utm_medium=devtools#images_without_dimensions)

### Jekyll plugins

- [jekyll-resize](https://github.com/MichaelCurrin/jekyll-resize)

### HTML

- [img tag](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img)
- [source tag](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/source)
- [picture tag](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture)