# Forge3D (text-to-cad): Real CAD Geometry from a Sentence, a Photo or a Drawing, Fully Offline

<!-- add image: ![Forge3D hero infographic](images/hero-infographic.png) -->
<!-- Hero poster: CHALLENGE / SOLUTION / IMPACT layout. Left: engineer manually modelling a simple part from a sketch. Centre: a desktop app taking text, image or PDF input and producing a STEP solid via a local AI model with a retry loop. Right: validated STEP file with a JSON record, "100% local, no API keys". -->

Ask a large language model to "write CAD code for a flange with six bolt holes" and you will usually get something that *looks* right and does not run. The code references functions that do not exist, forgets an import, or builds a solid that silently comes out empty.

**Forge3D** (the `text-to-cad` project) is a desktop application that turns a plain-English description, a photo of a part, or a PDF drawing into a real, manufacturable **STEP file**, using a language model that runs **entirely on your own machine**. No cloud APIs, no API keys, nothing leaving your computer.

---

## The problem

Simple prismatic parts such as plates, spacers, flanges and brackets make up a large share of everyday modelling work, yet each one still means opening a CAD package, sketching, constraining and extruding. Generative AI promises to shortcut that, but in practice there are several obstacles:

- **Models emit prose instead of code**, or code wrapped in explanations.
- **Generated code crashes**, and a crash in a one-shot workflow is simply a dead end.
- **Model-written code is untrusted** and should not run inside the host application.
- **"Success" can be empty**: a script can finish without error and still produce an unusable file.
- **Cloud AI is often not an option** for engineering data that must stay on the workstation.
- **Small local models behave in specific, reproducible bad ways**, such as vision models that "think" forever when asked to write code.

The interesting part of this project is not the model; it is everything wrapped around it.

## What the tool does

Forge3D accepts one of three inputs:

- **Text**: for example, a flange of a given outer diameter and thickness with a central bore and bolt holes on a pitch circle.
- **Image**: a photo or sketch of a part.
- **PDF drawing**: text is extracted from the drawing, and the first page can optionally be summarised by a vision model.

It then asks a local model to write a parametric script using the open-source build123d CAD library, executes that script safely, validates the resulting STEP file and shows it in a built-in 3D viewer. If the script fails, the real error message goes back to the model and it tries again.

<!-- add image: ![Main window](images/main-window.png) -->
<!-- Screenshot: the whole app after a successful run, with the prompt on the left, the generated solid (e.g. a flange) in the 3D viewer on the right, and the log console showing the attempts. -->

## Key features

- **Three input modes**: text prompt, image of a part, or PDF drawing, with drag-and-drop.
- **Local-only inference** through Ollama.
- **Self-correcting generation loop** driven by real execution errors, with a configurable number of attempts (three by default).
- **Isolated execution**: generated code runs in a separate process with a wall-clock time limit, never inside the application itself.
- **STEP validation**: a header check, a file-size sanity check and a full re-import of the geometry before a run counts as a success.
- **Built-in 3D viewer** rendering the STEP file with Three.js and OpenCascade compiled to WebAssembly.
- **Desktop UI** built with PySide6: live streaming log console, generation history, model selector and a settings dialog.
- **Traceability**: a small JSON record is saved next to every STEP file, capturing the model used, the number of attempts and the exact code that produced the part.

## How it works

The application is a pipeline of small, single-purpose stages:

1. **Input normalisation.** Text, images and PDFs are each turned into a prompt-ready description.
2. **Two-stage vision split.** For images and drawings, a vision model is used only to *describe* the part in words. A separate text model then *writes the code*. This split came from watching a reasoning-style vision model stall indefinitely and return nothing when asked to produce code directly; each model now does what it is actually good at.
3. **Prompt engineering.** A strict system prompt steers the model towards code-only answers and away from fragile operations. On a retry, a sterner prompt carries the previous error.
4. **Streaming local inference.** The model's answer streams into the log console, and the code block is extracted from it.
5. **Isolated execution.** The script runs in a separate subprocess with a timeout.
6. **Validation.** The STEP file is checked and re-imported. If anything fails, the error loops back to step 3.
7. **Display and record.** The validated part appears in the viewer, and its JSON record is written alongside it.

A practical detail for modest hardware: the same model is reused across retries, so a low-VRAM GPU never has to load a second model mid-generation. The default model choices are sized to fit in roughly 6 GB of VRAM.

```mermaid
flowchart TD
    I1[Text prompt] --> N[Input normalisation]
    I2[Image of a part] --> V[Local vision model<br/>describes the part]
    I3[PDF drawing] --> P[Text extraction<br/>+ optional vision summary]
    V --> N
    P --> N
    N --> PE[Prompt engineering<br/>strict code-only instructions]
    PE --> LLM[Local text model via Ollama<br/>streaming output]
    LLM --> X[Code extraction]
    X --> RUN[Isolated subprocess<br/>with timeout]
    RUN --> VAL{STEP valid and<br/>re-importable?}
    VAL -- no, error fed back --> PE
    VAL -- yes --> OUT[STEP file + JSON record]
    OUT --> VIEW[Built-in 3D viewer]
```

<!-- add image: ![Retry loop infographic](images/workflow-infographic.png) -->
<!-- Infographic: circular self-correction loop: Prompt, Generate code, Run in sandbox, Validate STEP; a red "error" arrow returning to Prompt and a green "pass" arrow exiting to a STEP file and 3D viewer. -->

## Tech stack

- **Python 3.11+**
- **Ollama** for local model serving (a general text model for code, a small vision-language model for images and drawings)
- **build123d** as the parametric CAD kernel the model writes against, and for STEP re-import validation
- **PySide6** for the desktop application
- **Three.js** and **occt-import-js** (OpenCascade WebAssembly) for the embedded 3D viewer
- **PyMuPDF** and **Pillow** for PDF and image handling
- **pytest** and **GitHub Actions** for testing

## Workflow walkthrough

1. **Launch the app** and check that the local model server is reachable; a setup checker verifies the environment.
2. **Describe the part.** Type a prompt such as "a cylindrical spacer 40 mm long, 30 mm outer diameter, 16 mm inner diameter", or drop an image or PDF onto the input panel.
3. **Generate.** Watch the model's output stream into the log console.
4. **Let the loop work.** If the first attempt crashes, the console shows the error and the retry; most of the project's value is visible here.
5. **Inspect the result** in the 3D viewer.
6. **Use the STEP file** in any CAD system, with the JSON record documenting exactly how it was made.

<!-- add image: ![Retry loop in the log console](images/retry-loop.png) -->
<!-- Screenshot: the log console on a run where attempt 1 failed with an error and attempt 2 succeeded. -->

<!-- add image: ![PDF drawing input](images/pdf-input.png) -->
<!-- Screenshot: a simple generated or public-domain PDF drawing loaded in the input panel next to the resulting 3D geometry. Do not use a real company drawing. -->

## Results and impact

No benchmark figures have been published for the project. Qualitatively, the project documentation reports that small local models handle prismatic parts such as plates, spacers and flanges well, and that wrapping the model in execution feedback, isolation and validation turns unreliable one-shot code generation into a loop that either delivers a verified STEP file or fails explicitly. Because everything runs locally, it is suitable for situations where design data cannot be sent to a cloud service.

## Security note

The application executes code written by a language model. That code runs in a separate process with a time limit, but it is not a hardened sandbox and runs with the user's permissions. The JSON record next to each part makes it easy to review exactly what was executed.

## Limitations and roadmap

Current limitations:

- **Complex organic or heavily filleted geometry often fails.** The prompts deliberately steer models away from fillets and chamfers, the largest single source of broken scripts.
- **PDF input is not true drawing interpretation.** It relies on extracted text and a vision summary.
- **Quality scales with model size.** Small local models do well on prismatic parts and struggle beyond that.

On the roadmap:

- Batch generation from a list of prompts
- Parametric re-generation: tweak a dimension without a new model call
- STL and 3MF export alongside STEP
- A library of proven part prompt templates

---

Source code is private. Interested in a demo or collaboration? Reach out via my portfolio: https://sagarshedage7.github.io
