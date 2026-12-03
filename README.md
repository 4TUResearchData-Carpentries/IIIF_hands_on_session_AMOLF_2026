# Seminar : Make your scientific images easier to view and reuse with IIIF

- Date: December 3rd, 2026 15:30 - 17:00
- Location : AMOLF, Amsterdam 
- Instructor: Leila Iñigo de la Cruz, Digital Skills Trainer at 4TU.ResearchData



# IIIF research workflow — local JupyterLab with `uv`

## Collaborative document 

[https://edu.nl/68cfc](https://edu.nl/68cfc)

## Toy dataset

[https://edu.nl/3bdn4](https://edu.nl/3bdn4)

## Slides

Slides are found [here](https://4turesearchdata-carpentries.github.io/IIIF_hands_on_session_AMOLF_2026/slides/iiif-4tu-introduction.html#/make-your-image-datasets-easier-to-view-and-reuse)  

## Hands-on session

Launch the interactive JupyterLab environment.
No local installation is required.

[![Launch Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/4TUResearchData-Carpentries/IIIF_hands_on_session_AMOLF_2026/main?urlpath=lab)

## Local setup (Windows PowerShell, macOS Terminal, or Linux shell)

### Project and Environment Setup

Create a course working directory somewhere convenient, for example your home directory, and then download the course environment file.

```bash
mkdir  ~/IIIF4Research
cd ~/IIIF4Research
curl -o pyproject.toml \
https://raw.githubusercontent.com/4TUResearchData-Carpentries/IIIF_hands_on_session_AMOLF_2026/refs/heads/main/iiif_uv_workshop/pyproject.toml
```

The `pyproject.toml` file defines the Python dependencies required for this course.

Verify that the file was downloaded successfully:

```bash
ls
```

Expected output:

```bash 
pyproject.toml
```
### Create and Synchronise the Environment

**Prerequisite:** install `uv` from the [official installation guide](https://docs.astral.sh/uv/getting-started/installation/). Verify with `uv --version`.

Run:

```bash
uv sync
```

This command will:

- create a local `.venv` folder if it does not exist;
- install all packages listed in `pyproject.toml`;
- create or update the `uv.lock` file.

### Register the Environment in Jupyter

Register the course environment as a Jupyter kernel:

```bash
uv run python -m ipykernel install --sys-prefix --name iiif-4tu --display-name "Python (4TU IIIF)"

```

This makes the environment available inside JupyterLab as:

```text
Python (4TU IIIF)
```


### Launch JupyterLab

Launch JupyterLab with:

```bash
uv run jupyter lab
```

In JupyterLab, click on the button **Python (4TU IIIF)** under Notebook.



## Make your image datasets easier to view and reuse with IIIF : Intro


### 1. Motivation: why IIIF?

Downloading files should not be the only way to explore visual research data.

The traditional approach to inspecting deposited research images involves:

- Finding a file in a dataset record.
- Downloading the original image.
- Opening it in suitable software.

This approach can be slow, inconvenient, dependent on local storage capacity and limited in terms of interoperability.

**An alternative approach:** retrieve, view and interact with images directly through web applications, without downloading the entire original file first.

### 2. What is IIIF?

**IIIF (International Image Interoperability Framework)** is an open set of web standards that allows repositories, libraries, archives, museums and research services to make visual resources accessible in a standardised way that different applications can understand.

IIIF enables researchers to:

- Inspect large, high-resolution images directly in a browser.
- Retrieve specific image regions, sizes and resolutions.
- Describe sequences and collections of images.
- Aggregate images from different repositories.
- Annotate and compare images.
- Reuse images across compatible applications.

### 3. How does IIIF work?

IIIF provides two complementary APIs:

| Image API | Presentation API |
|---|---|
| Retrieves visual content | Describes visual content |
| Provides access to image pixels | Describes how images should be presented |
| Supports cropping, resizing and rotation | Provides labels, metadata and image order |
| Enables thumbnails and deep zoom | Connects images, image services and annotations |

**Image API:** Give me the pixels.

**Presentation API:** Tell me what I am looking at.

### What is a IIIF Manifest?

A IIIF Manifest is a structured JSON-LD document, defined by the Presentation API, that describes:

- What the images represent.
- Which images belong together and in what order.
- Where and how to retrieve the images.
- What metadata and annotations are associated with them.

The Manifest does not contain the images themselves. It describes and connects them.

### What is JSON-LD?

JSON-LD (JavaScript Object Notation for Linked Data) is a standard for representing structured, machine-readable and interconnected information on the web.

- **JSON** provides the structure of the document.
- **Linked Data** provides shared meaning to its elements and allows references to other web resources.
- **IIIF** defines a common vocabulary and data model that compatible applications can interpret.

### 4. Accessing IIIF images from 4TU.ResearchData

1. Find a dataset in [4TU.ResearchData](https://data.4tu.nl/).
2. Locate the **Interoperability** section of the dataset page.
3. Copy the IIIF Manifest URL.
4. Open an IIIF-compatible viewer.
5. Paste the Manifest URL and explore the images.

One standard Manifest URL can open the same dataset in multiple compatible applications.

### 5. IIIF tools: different applications, same standard

#### Viewing, browsing and comparing images

- [Theseus Viewer](https://theseusviewer.org/)
- [Mirador](https://projectmirador.org/) — image comparison and annotations.
- [Universal Viewer](https://universalviewer.io/) — general-purpose IIIF viewer.
- [Clover IIIF](https://samvera-labs.github.io/clover-iiif/) — Presentation API viewer.

#### Building and enriching visual resources

- [Digirati Manifest Editor](https://manifest-editor.digirati.services/) — inspect, edit and enrich manifests.
- [Annona](https://ncsu-libraries.github.io/annona/) — web display and annotations.
- [OpenSeadragon](https://openseadragon.github.io/) — deep-zoom image viewing.
- [Allmaps](https://allmaps.org/) — georeferencing IIIF maps.

Not every viewer supports every IIIF feature. Choose the application that fits your research workflow.

### 6. Preparing image datasets for IIIF access

To facilitate IIIF access when depositing images in 4TU.ResearchData:

- Deposit images as individual files rather than exclusively inside a ZIP archive.
- Prefer open, well-documented file formats.
- Use clear and consistent filenames, particularly for image sequences.
- Include a README describing the content, provenance and research context.
- Provide relevant metadata, such as scale, sample, time, location and instrument.
- Check that images can be opened using standard software before depositing them.

Examples of recommended formats for IIIF access include TIFF, JPEG, PNG and JPEG 2000. PDF support depends on the ability to render its pages as images.

A ZIP archive can still be provided for convenience alongside individually accessible image files.

Better documentation and metadata make the resulting IIIF Manifest more useful.

## 7. IIIF and proprietary image formats

IIIF does not prescribe how images must be stored.

The IIIF image server must be able to decode the original file format and deliver a standardised image representation to the viewer.

Proprietary microscopy formats, such as `.czi`, `.lif` and `.nd2`, may contain:

- Multiple fluorescence channels.
- Multidimensional image arrays.
- Acquisition metadata.

Delivering a JPEG representation through IIIF does not necessarily preserve all this scientific information.

**IIIF standardises how we access images, not how we store them.**

Open scientific file formats and interoperable access protocols are complementary approaches.

## 8. What IIIF does not do

IIIF does not:

- Change the scientific content of the original files.
- Validate scientific correctness or data quality.
- Replace a README, methods documentation or domain-specific metadata.
- Replace licensing or access-condition decisions.
- Automatically support every proprietary image format.


## Key takeaways

- IIIF facilitates the discovery, inspection and reuse of visual research data without requiring users to download entire original image files first.
- The Image API retrieves pixels, while the Presentation API describes and organises visual resources.
- A Manifest is a machine-readable description that connects images, metadata, image services and annotations.
- Different applications can consume the same IIIF resources, enabling interoperability.
- Depositing well-documented images as individual files in open formats facilitates their reuse.
- IIIF complements, rather than replaces, good research data management practices.



## Hands-on session 1: View, explore and edit deposited microscopy images 

- Open different image datasets  at 4TU.ResearchData
    -  High-throughput single-molecule microscopy images. [View dataset](https://data.4tu.nl/datasets/bcf01712-4f8d-4f12-bfc6-84fed4ddc086)
    -  Port City Atlas map. [View dataset](https://data.4tu.nl/datasets/8289a903-7ccf-401b-af66-f5b3c9abe4b6)
    -  Historical Antarctic aerial images and labels used to train semantic-segmentation workflows. [View dataset](https://data.4tu.nl/datasets/052fa1dc-cf10-4bef-8b64-aeda99fbe3a4)
    -  Microscopy images budding yeast . [View dataset](https://edu.nl/3bdn4 )
- Explore the landing page of the dataset, the files
- Check the IIIF manifest in the browser 
- Open the [IIIF Manifest Editor Digirati](https://manifest-editor.digirati.services/)
    - Copy and paste the manifest urls of each datasets and explore! 

### Add research annotations in Digirati
1. Select a microscopy Canvas and zoom in to a region containing cells.
2. Open **Annotations** in the left toolbar, then **Create empty page** (if needed) and **Add annotation**.
3. Draw a circle around one cell or use a polygon for an irregular boundary.
4. Select **HTML annotation** and enter `candidate alive`, `candidate dead` or `uncertain`. 
5. Repeat for several cells on two images. Use consistent labels. Click **Create** each time.
6. Click **Preview → Theseus** and **Show annotations** on the relevant Canvas. Select annotations to inspect the regions and descriptions. Try navigating to the other annotated image.
7. Go back to Digirati and download the edited manifest. 
8. See the differences with the previous one. 

### Publish a derived manifest (optional)
A manifest is a portable JSON-LD document. To share your work, create a public GitHub repository (only if licensing and privacy permit), commit the exported JSON, enable GitHub Pages and use the resulting HTTPS URL, e.g. `https://USERNAME.github.io/REPOSITORY/annotated-manifest.json`.

Follow [this tutorial](https://hackmd.io/@0Gb1si3JS7ebf7pZDO7CqQ/r1gJiDHVk7x) for publishing an enriched manifest with Github Pages

---

## Hands session 2: Analyze deposited images using Python


[![Launch Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/4TUResearchData-Carpentries/IIIF_hands_on_session_AMOLF_2026/main?urlpath=lab)

In case the API dont work in the Binder setup, follow the local setup:

### Local setup (Windows PowerShell, macOS Terminal, or Linux shell)

#### Project and Environment Setup

Create a course working directory somewhere convenient, for example your home directory, and then download the course environment file.

```bash
mkdir  ~/IIIF4Research
cd ~/IIIF4Research
curl -o pyproject.toml \
https://raw.githubusercontent.com/4TUResearchData-Carpentries/IIIF_hands_on_session_AMOLF_2026/refs/heads/main/iiif_uv_workshop/pyproject.toml
```

The `pyproject.toml` file defines the Python dependencies required for this course.

Verify that the file was downloaded successfully:

```bash
ls
```

Expected output:

```bash 
pyproject.toml
```
#### Create and Synchronise the Environment

**Prerequisite:** install `uv` from the [official installation guide](https://docs.astral.sh/uv/getting-started/installation/). Verify with `uv --version`.

Run:

```bash
uv sync
```

This command will:

- create a local `.venv` folder if it does not exist;
- install all packages listed in `pyproject.toml`;
- create or update the `uv.lock` file.

#### Register the Environment in Jupyter

Register the course environment as a Jupyter kernel:

```bash
uv run python -m ipykernel install --sys-prefix --name iiif-4tu --display-name "Python (4TU IIIF)"

```

This makes the environment available inside JupyterLab as:

```text
Python (4TU IIIF)
```


#### Launch JupyterLab

Launch JupyterLab with:

```bash
uv run jupyter lab
```

In JupyterLab, click on the button **Python (4TU IIIF)** under Notebook.

## References for further reading

### IIIF

- [IIIF Consortium](https://iiif.io/)
- [Image API 3.0](https://iiif.io/api/image/3.0/)
- [Presentation API 3.0](https://iiif.io/api/presentation/3.0/)
- [IIIF Cookbook](https://iiif.io/api/cookbook/)
- [IIIF Training Materials](https://training.iiif.io/)

### Practical tools

- [Digirati Manifest Editor](https://manifest-editor.digirati.services/)
- [Theseus Viewer](https://theseusviewer.org/)
- [Manifest Editor Documentation](https://manifest-editor-docs.netlify.app/)


### 4TU.ResearchData

- [4TU.ResearchData Repository](https://data.4tu.nl/)
- [WebAPI Documentation](https://data.4tu.nl/api/docs)
- [Djehuty Documentation](https://djehuty.4tu.nl/)
- [Preferred File Formats](https://data.4tu.nl/s/documents/Preferred_File_Formats_2023.pdf)

### Open and standardised formats

- [4TU.ResearchData Preferred Formats](https://data.4tu.nl/s/documents/Preferred_File_Formats_2023.pdf)
- [Library of Congress Recommended Formats](https://www.loc.gov/preservation/resources/rfs/)
- [Open Microscopy Environment](https://www.openmicroscopy.org/)
- [OME-Zarr](https://ngff.openmicroscopy.org/)
- [Bio-Formats: The solution for reading proprietary microscopy image data and metadata](https://www.openmicroscopy.org/bio-formats/)
