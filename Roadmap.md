The longterm goal is to make publicly ***and portably*** available all the data that drives the jazzbutcher.com website.

This is an audacious goal, but possible by breaking the goal into sizable chunks.

There are distinct _types_ of data:

* Media
* Data
* Contextual glue (It is important also to properly _attribute_ sources and provenance of data)

Broadly stated, here are the goals for this information:

* Media - Currently Amazon S3 bucket.  Longterm, should be stored on archive.org
* Data - All data should be deliverable, upon demand, as structured JSON (or markdown, or similar).

There are proofs-of-concept at providing some database-backed Data via APIs.  These data endpoints are currently only used internally by the V2 website, and are not yet formally available to the public.

A website re-write could be accomplished once all data is available via APIs.