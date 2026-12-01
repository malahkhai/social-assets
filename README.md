# social-assets

This repository hosts social post images for brand accounts.

Images are grouped by brand, then by post:

```
<brand>/<YYYY-MM-DD>-<slug>/
  slide-01.jpg
  slide-02.jpg
  ...
  post.json
```

Each `post.json` stores the caption, hashtags, and the slide text used to generate the post.

These files are meant to be posted as TikTok photo-mode slideshows (1080×1920 JPEG). The raw GitHub URLs can be used by a scheduling tool.

Do not store secrets, private user data, or unpublished personal stories here. This repository is public.
