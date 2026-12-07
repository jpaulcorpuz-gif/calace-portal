# CAL ACE portal (portal.calacenursingacademy.com)

Serves the student-facing pages under one CAL ACE address on Vercel:
/register, /student (and /student/pay), /rna, /hha, /bls, /ceu (and /ceu/register, /ceu/checkin).

Nothing is copied here: `vercel.json` passes each path through to the GitHub Pages site of its own repo
(jpaulcorpuz-gif.github.io/<page>/), and /calace-tracker/assets/ to the tracker's shared scripts.
Push to a page's own repo as usual; the change shows here as soon as GitHub Pages updates.
