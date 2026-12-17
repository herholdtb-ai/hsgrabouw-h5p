# HS Grabouw H5P content (public)

Extracted H5P activities used by the Grabouw High School LMS. Teaching content only: never put learner data here.

Each activity is one folder (the folder name is what teachers type in the LMS), containing the unzipped `.h5p` file:

```
fractions-grade10/
  h5p.json
  content/content.json
  H5P.Foundation-1.x/ ... (all libraries the activity needs)
```

Create activities in the free Lumi desktop app, export as `.h5p` (with libraries included), and give the file to the LMS administrator, who unzips it into a new folder here.

The LMS loads the files through the jsDelivr CDN: `https://cdn.jsdelivr.net/gh/herholdtb-ai/hsgrabouw-h5p@main/<folder>/`. jsDelivr can keep an old copy of a branch for up to 12 hours; the administrator can give a teacher `folder@<commit>` to use a fixed version instantly.
