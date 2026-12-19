# Get Hired landing page

Serve this directory directly. The site uses native HTML, CSS and JavaScript, with no build step or runtime dependencies.

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

Open [the local preview](http://127.0.0.1:4173/). See [the design notes](DESIGN.md) for behavior and verification.

The page currently recommends `npm i -g get-hired@0.1.2`. Before updating the command in the hero and installation section, [verify the public package on Windows and Linux](https://github.com/Naseer-010/Get-hired/blob/master/docs/distribution.md#publish-when-ready). Update the version link, displayed release and install text together. Both platforms can use the same command.

The terminal recording is an offline session from Get Hired 0.1.2. It uses simulated job data and a sample profile. If you update the recording, update the poster, captions, chapter times and transcript together.

At deployment, point `og:image` and `twitter:image` to the absolute URL of `social-preview.png` on the production origin. Set `twitter:card` to `summary_large_image` and add the canonical URL for that origin. DM Sans and the included Lucide icons have separate [font](OFL.txt) and [icon](LUCIDE-LICENSE.txt) notices.

Deploy the repository root as a static site. For GitHub Pages, push this folder to a separate repository and choose **Deploy from a branch**, then **main** and **/ (root)**.
