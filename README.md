# Stephen Salvi — Engineering Portfolio

Live site: https://stephen-salvi.github.io/

## Add photographs to an existing project

1. Open the repository and navigate to its project folder under `images/` (e.g. `images/fea/`). If the folder does not exist yet, create it locally and drag the folder into the appropriate directory in GitHub's Upload files view.
2. Use lower-case filenames with two-digit prefixes to control the carousel order, e.g. `01-cover.jpg`, `02-side-view.jpg`, `03-mesh.png`, `04-results.png`. JPG/JPEG, PNG, WebP, GIF and AVIF are supported; uppercase extensions also work. Avoid spaces and use hyphens.
3. Select **Add file → Upload files**, drop the photos into the correct project folder and commit to `main`. GitHub Pages discovers all supported images in the folder during its next build. No HTML edits or individual path lists are needed.

If a project has a `cover:` entry in `_data/projects.yml`, that exact filename is displayed first. The existing FEA project keeps its `TrussWIDE.JPG` cover; remove the override if you prefer numbered ordering. Photos are not renamed by the site.

## Add a new project

Create an image folder with a short lowercase, hyphenated name, e.g. `images/cnc-fixture/`. Upload its numbered photos. Then edit `_data/projects.yml` and append a new entry (keep the indentation):

```yaml
- folder: cnc-fixture
  title: CNC Fixture
  category: Mechanical design · Machining
  description: A short statement of the project objective.
  details: A few sentences on design, manufacturing, challenges and results.
```

The `folder` value must exactly match the subfolder name. The order of entries determines the order of project cards. If a description contains YAML punctuation such as a colon followed by a space, enclose it in double quotes. Commit to `main` to publish. Check **Actions** for your latest Pages build.

## File structure

```text
index.html               # website layout, carousel and image discovery
_data/projects.yml      # edit project titles, descriptions and folder names here
images/                 # one folder per project
  fea/
    TrussWIDE.JPG
    TrussSIDE.JPG
  cnc-fixture/           # example future project
    01-cover.jpg
    02-machining.jpg
```

The site uses GitHub Pages' Jekyll build to discover images automatically. Open the deployed site to preview it; directly opening index.html from disk will not process the Jekyll data tags.
