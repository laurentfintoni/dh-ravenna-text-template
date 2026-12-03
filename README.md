# Text analysis template (text track) for Digital Humanities & Data Management per i Beni Culturali (86145, B5079, 48693) 

This repo is the template for the text analysis track for the Digital Humanities & Data Management per i Beni Culturali (86145, B5079, 48693) class, and one of three possible tracks students can choose for the 2026/27 final exam. 

## Overview

This template lets you create a small website to display your text analysis, either as an essay or as a scrolling story (see "Choose a storytelling shape" below).  

It includes two pages: the home page (or essay page), where you tell your story by presenting your analysis (wordclouds, statistics etc.), and a corpus page that lists the texts you used and lets anyone open them in Voyant with one click. 

The CSV file located at `_data/corpus.csv` is your data table, which you must combine with the data you have decided to extract from your objects of study. See [slides for lessons 05-08](https://github.com/laurentfintoni/dh-ravenna-26-27/tree/main/lessons) for more information. 

You do not need anything else but you can absolutely add things if you want. Lesson 10 will offer some ideas. 

⚠️⚠️

The template is pre-loaded with placeholder texts. **Replace them with your own.**

This README.md file will be copied with the template. You must **replace it with your own** before submitting your project! See the exam guidelines and slides for lessons 10-13. 

⚠️⚠️

## How to use this template 

1. **Copy the template to your own GitHub account.** Click the green **Use this template** button, then **Create a new repository**. Give it the name you want (short, no spaces). Keep it **Public**.
2. **Publish it.** In your new repository: **Settings → Pages**. Under *Branch* choose **main**, then **Save**. After one or two minutes your site is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.
3. **Add your corpus.** Put your text files in the `corpus` folder and describe them in `_data/corpus.csv` (see below).
4. **Write your essay or story.** Edit `index.md`: the headings are a guide, you can replace them or add to them, but the structure should remain (question, corpus, methodlogy, findings, limitations). The style of your essay (traditional or scrollytelling) can be changed in this page too (see below).
5. **Edit the settings**: Open `_config.yml` using GitHub (pen icon) or an editor of your choice and change the title, description and authors. **Edit only the text inside the quotation marks**.

## What is in the template

| File or folder | What it is | Do you edit it? |
|---|---|---|
| `index.md` | Your essay or story | Yes |
| `_layouts/story.html` | Makes the scrolling story work | No |
| `corpus.md` | The corpus page | Only the short description at the top |
| `about.md` | The About page: your project documentation | Yes |
| `_data/corpus.csv` | The table that describes each text: your metadata | Yes |
| `corpus/` | Your texts | Yes |
| `figures/` | Images for the essay or story (PNG) | Yes |
| `_config.yml` | Title, description and authors of the site | Once |

## Choose a storytelling shape

You can choose to present your essay in one of two formats, which you can switch whenever you want: 

- **Essay** (default): a normal page, read from top to bottom.
- **Scrolling story**: your results unfold as the reader scrolls. Each figure stays fixed on one side of the screen while your text about it scrolls past, then the next figure takes its place. The introduction, method, limits and sources stay normal text above and below.

To choose, open `index.md` and change the line at the top:

- `layout: default` for the essay
- `layout: story` for the scrolling story

For the story to work, write each result like this, as in the template: the figure on its own line, then the caption in *italics* on the next line, then your text about it.

```
![What the figure shows, for people who cannot see it](figures/figure1.png)

*Figure 1. The caption: which tool and which view produced it.*

Your text about figure 1.
```

- The story starts at the first figure and ends at the next `##` heading after the last figure (in the template, *Limits*).
- Figures must be images in the `figures` folder (PNG). Live Voyant panels are not supported.
- On phones, and when the page is printed, the story is shown as a normal essay.

## Your corpus: one file per text

Each text in your corpus should be one plain text file in the `corpus` folder. This works for longer texts such as letters, chapters or articles, and for short ones such as catalogue records or archival descriptions.

- Save each text as a plain text file (`.txt`, UTF-8) with a short name without spaces: `text01.txt`, `text02.txt`.
- Upload them to the `corpus` folder: **Add file → Upload files**.
- Delete the placeholder files!
- Add one row per text to `_data/corpus.csv`, with the file name in the `filename` column and the metadata based on your model.

Depending on the length of your texts you should aim for 10-15 files. If each text is long (for example 5,000 words), 8-10 might be enough. The right length can only really be understood once you start the text analysis. 

The corpus page builds the Voyant link from the files it finds in the `corpus` folder.

## Columns in corpus.csv

Each template comes with its own .csv database that you must add to or update based on your data model. 

This is what each existing column 'does' and how you can use them. Remember every row of this table = one object (entity) in your story. 

| Column | What to write |
|---|---|
| `objectid` | A short identifier **without spaces** |
| `filename` | The name of the file in the `corpus` folder: `text01.txt`. |
| `title` | The title of the text |
| `creator` | The author |
| `date` | The date of the text |
| `language` | The language using ISO 639-1 for the code |
| `description` | Short description of the text |
| `subject` | Keywords, separated by semicolons |
| `source` | Where the text comes from |
| `source_url` | The web address of the source (optional) |
| `wikidata` | The Wikidata address of the author or the work (optional, can be replaced by another authority control) |
| `rights` | The licence or rights statement |
| `text_origin` | How you got the text: existing transcription, OCR, typed by hand, generated with an AI tool. If you corrected it, say so. |

Every column of `_data/corpus.csv` is shown in the table on the Corpus page, in the same order as in the file, with the column name as its label. Only `filename` and `source_url` are not shown as columns: they turn the title and the source into links.

- **Add your own columns** after the existing ones, following your metadata model. They appear on the Corpus page automatically.
- **Name each column the way you want its label to read.** Underscores are shown as spaces and the first letter is capitalised, so `text_origin` reads "Text origin".
- **You can delete columns you don't need**, but keep `objectid` (your identifier), `title`, and `filename` (it links each title to its text file). If you use `source_url` then you must also keep it so the links to the sources are automatically created. 
- **To keep a column but not make it visible on the site**, start its name with `_`, for example `_notes`. Use this for working notes.
- **Web addresses** (starting with `http`) are shown as links.

## Editing the data table (corpus.csv)

The safest way to edit it:

1. Open `_data/corpus.csv` on GitHub and click the download button.
2. Open it in a spreadsheet programme (LibreOffice Calc, Excel, Google Sheets), remember to be careful about how certain programs handle csv!
3. Edit, then save or export as **CSV, UTF-8**, with the same file name: `corpus.csv`.
4. On GitHub, open the `_data` folder, then **Add file → Upload files**, drop the file in, and **Commit changes**. It replaces the old one.

Small corrections can be made directly on GitHub. 

## Analysing the corpus in Voyant

To analyse your corpus in Voyant, you have two options: use the template's built-in Voyant link (see below) or simply manually upload the files to Voyant yourself. The template's built-in link is there to make it easier for me (and other people) to open your corpus without downloading the files. 

To use the built-in link: 

1. Open the **Corpus** page of your published site and click the Voyant link. This will open Voyant with the texts in your corpus folder. 
2. Explore. Useful views to start with: *Cirrus* (word cloud), *Trends*, *Contexts*, *Summary*.
3. To keep a view, use the export icon at the top right of its panel and choose **Export a PNG image**. Upload the image to the `figures` folder.

Voyant reads your texts from your site each time you click the link. Your corpus lives in your repository, not on Voyant. Always export the figures you use: do not rely on Voyant keeping your session! 

If Voyant is slow or unavailable, open `_config.yml` and change the `voyant` address to another server, for example `https://voyant.lincsproject.ca`.

## Adding a figure to the essay

In `index.md`, a figure is one line:

```
![Word cloud of the corpus: "letter" and "archive" are the largest words](figures/figure1.png)
```

The words inside the square brackets are the **alt text**: describe what the figure shows for someone who cannot see it. Under the figure, add a caption that names the tool and the view.

## If something goes wrong

| What you see | What to check |
|---|---|
| A red cross next to your last commit, and the site does not update. | Usually `_config.yml`: every line needs the space after the colon and both quotation marks. Compare it with the original template. |
| The corpus table is empty or columns are shifted. | `_data/corpus.csv` must keep its first row of column names, and each row needs the same number of columns. |
| Voyant shows an error or an empty corpus. | The link only works from the published site. Check that the files are in the `corpus` folder and end in `.txt`. |
| Accented letters look wrong. | Save the file again with **UTF-8** encoding. |
| A figure does not appear. | The file name in `index.md` must match the file in `figures` exactly, including capital letters. |
| Your changes do not appear. | Wait two minutes, then reload the page while holding Shift. |

## Your About page

Your site has a third page, **About**, linked in the menu at the top of every page (`Essay · Corpus · About`). Use it for your project documentation; the essay is for your analysis.

1. Open `about.md` and click the pencil.
2. **Keep the lines between the dashes at the top** (`---`, `title: ...`, `---`) and the menu line under them.
3. Replace the sample sections with your own text, written in Markdown (as in lesson 03): `##` for a heading, `-` for a list, `[text](address)` for a link.
4. Click **Commit changes**, wait two minutes, then reload `https://YOUR-USERNAME.github.io/YOUR-REPO/about.html` while holding Shift.

Do not rename or move `about.md`.

## Don't forget! 

- Licenses for your materials. 
- All the prototype requirements in the [guidelines](https://github.com/laurentfintoni/dh-ravenna-26-27/blob/main/exam_guidelines.md). 

## Credits and licence

Text analysis with [Voyant Tools](https://voyant-tools.org) (Stéfan Sinclair and Geoffrey Rockwell). The site is built by GitHub Pages with the Minimal theme. The template itself (its pages, settings and placeholder files) is released under CC0 1.0 (see `LICENSE`), the same as the Minimal theme. 

## GenAI Disclosure

This template was scaffolded and auto-generated with Claude Code (Fable 5.2 and Opus 5.5 models). Full documentation of the prompts, 'reasoning', and generated outputs are available on request (I do not automatically share those to avoid putting generated text back into the world). Code and copy for the template is always reviewed and, when needed for code and almost always for copy, proofread and edited by me. 