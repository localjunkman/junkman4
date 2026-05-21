VERCEL UPLOAD SETTINGS

This project is intentionally packaged as a plain static site.

Use these Vercel settings:
- Framework Preset: Other
- Build Command: leave empty / None
- Output Directory: public
- Install Command: leave empty / None

The important files are:
- vercel.json at the project root
- package.json at the project root
- public/index.html
- public/assets/...
- public/services/..., public/locations/..., etc.

Do not upload only the contents of the public folder unless you also change Vercel output settings back to root. Upload/import the full folder that contains vercel.json, package.json, and public.
