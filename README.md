# Zuorui Lyu · Kyoto University

Production builds from master on Netlify using Hugo Extended 0.162.0 and Go modules. Run `hugo server` for local development. Build with `hugo --gc --minify`.

- Edit data/journals.json for both the publications list and RSS. Use bare DOIs. Order is preserved.
- profile/_index.md sets HugoBlox section order. Custom blocks live in layouts/_partials/hbx/blocks.
- assets/coast.css controls typography and responsive layout.
- The previous content directory, exampleSite and legacy configuration are historical reference only. The original site is at commit 62b5a09. Avoid the old update_wowchemy.sh script.
- To roll back, revert the migration commit and push the revert to master.
