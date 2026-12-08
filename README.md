# inordic-content

Posts shown on [inordic.pl/warsztat](https://inordic.pl/warsztat).

Each file in `posts/` is one post: `posts/<facebookPostId>.json`, with the Polish original and the English and Ukrainian translations. The files are written by a machine and read when the site is built. Do not edit them by hand: a re-run of the post overwrites the file.

The shape of a file is checked by the `@callai/site-posts` package. A file that does not pass the check is skipped by the site build.
