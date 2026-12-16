# Website release checklist

## Production deployment

The production site is GitHub Pages at `https://diverti.app`. The repository's
`.github/workflows/deploy.yml` workflow is named **Deploy to GitHub Pages** and
is triggered manually (`workflow_dispatch`); pushes alone do not deploy.

1. Review and approve the website changes. Integrate the approved revision into
   `main` using the repository's normal review process.
2. In GitHub, open **Actions → Deploy to GitHub Pages → Run workflow** and run
   it from `main`.
3. Wait for both **build** and **deploy** jobs to succeed. Record the run URL,
   deployed commit SHA, and deployment time in the launch record.
4. If either job fails, do not announce the new website as live. Correct the
   failure and start a fresh manual run from `main` after review.

## Production verification

After a successful deployment, check the public site in a clean browser and
record the results:

- Confirm `https://diverti.app/`, `/support/`, and `/privacy/` return HTTP 200
  over HTTPS and show the new revision. Confirm the home page no longer shows
  pre-launch copy.
- Check the Apple badge image renders and the badge, header, footer, and support
  download links open the DIVERTI US App Store listing
  (`https://apps.apple.com/us/app/diverti/id6836024908`).
- Use the mobile navigation at 320, 375, and 393 CSS pixels; verify its open,
  close, Escape, and page-link behavior. Review the main page sections and form
  for clipped content or horizontal overflow. Also review tablet and desktop
  widths.
- Open the sample report from both its preview and text links. Confirm the PDF
  loads, has seven pages, and is the intended public sample.
- Verify signup validation without entering personal data. For an end-to-end
  submission, use an owner-approved test address and verify Formspree accepts
  it and the confirmation is announced. Do not use a customer address or health
  information.
- Check the privacy page date and confirm its on-device storage, lookup,
  export, support-email, and product-update descriptions match the app and
  website behavior.
- Check page title, canonical URL, description, Open Graph and Twitter tags,
  and social image URL in the deployed HTML. Inspect the live social preview
  with the launch team's preview tool if available.
- Save desktop and mobile screenshots with the release record.

## Rollback

GitHub Pages keeps the current public site in place if a new build or deploy
fails. If the new site deploys but has a blocking issue:

1. Pause launch promotion and record the failing deployment run and deployed
   commit SHA.
2. Revert the website release commit (or restore the last known-good site
   revision) through the normal review process and integrate that rollback into
   `main`.
3. Manually run **Deploy to GitHub Pages** from `main` again. Wait for both
   jobs to succeed.
4. Repeat the production verification above, confirm the prior copy is live,
   and record the rollback commit, workflow run, and verification time.

Keep the previous successful workflow run and commit SHA with the launch record
as the known-good reference. Do not treat a green build by itself as proof that
the public site or its links are correct.
