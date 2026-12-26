# Changelog

See also the [releases](https://github.com/eduardoabreu81/sd-webui-tagcomplete-neo/releases).

## v0.7.0 - Live Tag Colorizer: Syntax and Weights

- **The syntax is colored too** - weights, prompt editing, `BREAK` / `AND`, LoRAs, wildcards, variants and comments, each in its own color, and an unmatched bracket is underlined
- **Weights you can see** - the text is shaded by its final weight: warm above 1, cool below 1
- **Hires. fix prompts** - the colorizer now covers these boxes as well
- **The hint of an empty prompt box is back** - it disappeared while the colorizer was on
- **Right colors for your theme** - dark and light colors were swapped when the WebUI theme differed from the system theme

## v0.6.2 - LoRAs From Every LoRA Folder

- **LoRAs kept outside `models/Lora` show up in the autocomplete** - LoRAs in the folders of `--lora-dirs`, and the ones Forge Neo shares with ComfyUI or A1111 through `--forge-ref-comfy-home`, `--forge-ref-comfy-yaml` or `--forge-ref-a1111-home`, were missing from the list. Every LoRA folder is now searched, in the same order Forge uses, and the preview thumbnails, the info `.json` and the trigger words come from those folders too ([#10](https://github.com/eduardoabreu81/sd-webui-tagcomplete-neo/issues/10), thanks to [@Cyril-lab1](https://github.com/Cyril-lab1))
- **LoRA autocomplete works on reForge** - reForge keeps its LoRA folders as a list, and the extension found no LoRA there at all. It now reads reForge's own folder list, including the extra LoRA folders set in its settings.

## v0.6.1 - Colorizer Stays In Line

- **The colored prompt no longer drifts away from what you type** - with Windows display scaling (125% and similar), some prompts wrapped a word on a different line in the colored layer than in the real text box. From there on, lines looked like they had extra spaces at the end and edits in the middle of the prompt showed up away from the cursor. The colorizer now measures the text box exactly, so both layers wrap the same way.

## v0.6.0 - Live Tag Colorizer

- **The prompt colored as you type** - Danbooru tags in the colors of their category, LoRAs, embeddings and `__wildcards__` in their own color, in the positive and negative prompts of txt2img and img2img. Off by default: Settings > Tag Autocomplete > Live Tag Colorizer, then Reload UI. Ported from Prompt Studio Neo
- **Autocomplete in img2img on reForge (Gradio 6)** - suggestions now also show up in img2img's prompts, which reForge only builds when the tab is first opened
- **Faster start on reForge and A1111** - the extension no longer makes the WebUI load a checkpoint while the extensions are being loaded

## v0.5.5 - Forge Neo's New Presets

- **LoRA filter and ANIMA prefix follow the UI preset again** - on a Forge Neo with the [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680), the preset list shows names such as *Z-Image-Turbo* instead of *zit*, which turned the architecture filter off and the ANIMA artist prefix to its fallback; both now read the preset's model, presets of your own from the **Preset Editor** included

## v0.5.4 - Clicking a suggestion while editing a tag

- **A click on a suggestion always inserts it**: editing a tag already in the prompt (for example erasing the end of `hand on own chest` to pick another one) could leave a list you could see but not click ([#9](https://github.com/eduardoabreu81/sd-webui-tagcomplete-neo/issues/9))
- **Multi-word tags replace every word you typed**: `hand on own ch` now completes to `hand on own cheek`, instead of `hand hand on own cheek`

## v0.5.3 - Suggestions that keep up

- **The list follows your typing**: it no longer gets stuck on the tags of the first letter, suggests a word you typed earlier, or disappears halfway through a tag ([#9](https://github.com/eduardoabreu81/sd-webui-tagcomplete-neo/issues/9))
- **Works with Forge Neo's "Delay before a prompt edit is sent to Gradio"**: the suggestions update with every key even with the delay turned up, so you keep smooth typing and an up-to-date list ([#9](https://github.com/eduardoabreu81/sd-webui-tagcomplete-neo/issues/9))

## v0.5.2 - Clicking a suggestion

- **The suggestion list stays open while you click it**: a click held a bit longer, or dragging the list's scrollbar, no longer closes the list before the tag is added, and after clicking a tag you can keep typing without clicking back into the prompt ([#9](https://github.com/eduardoabreu81/sd-webui-tagcomplete-neo/issues/9))

## v0.5.1 - Tags that start with a symbol

- **ANIMA artists without typing `@`**: with a tag file whose artists are written `@name`, typing the first letters of the name suggests them again, and your frequent ones (✨) come back to the top. The same goes for any tag word after a symbol, like `(artist)` or `:3` ([#8](https://github.com/eduardoabreu81/sd-webui-tagcomplete-neo/issues/8))

## v0.5.0 - Tags with spaces

- **Type tags with spaces**: `long hai` now suggests `long_hair`, and picking it replaces both words. Prompts written in plain sentences keep suggesting single tags as before ⭐
- **Faster sorting** of suggestions when "Recent, then frequent" frequency sorting is on ⭐

## v0.4.0 - Prompt helpers

- New `Dim results the prompt already contains` and `Choosing a tag the prompt already contains selects it instead of adding a duplicate` settings (both on by default). The selection only happens when the typed word sits alone between commas; inside brackets or weights the tag is inserted as before
- New `Prompt formatter` setting (Off / Manual (Alt+Shift+F) / Automatic (on blur), default Manual) and `Prompt formatter ends each line with a comma`. Tags are joined with `, ` or `,` following `Append space on tag autocompletion`; bracket contents, quoted text and line breaks stay as written, and prompts with unbalanced brackets or quotes, or plain number lists, are left untouched
- Ideas adapted from [ComfyUI-Autocomplete-Plus](https://github.com/newtextdoc1111/ComfyUI-Autocomplete-Plus) (MIT)

## v0.3.2 - Settings apply right away

- Setting changes now reach the extension through Forge Neo's `onOptionsChanged` callback. The Apply settings listener used a selector that does not exist in Forge Neo, and on page load the extension read the values from server startup before the current ones arrived (#7)

## v0.3.1 - ANIMA artist prefix fix

- `Auto-prefix Danbooru artist tags with '@' for ANIMA-based checkpoints` now decides from the UI Preset. Forge Neo only sends the checkpoint hash to the browser on page load or a settings change, so the CivitAI lookup could check the previous checkpoint, both missing the prefix on ANIMA and adding it on other models. The lookup stays as a fallback when there is no UI Preset (#7)

## v0.3.0 - LoRAs that match your model

- New `Filter Loras by the architecture of the UI preset` setting (Off / Hide other architectures / Show matching first, default Show matching first). The architecture is read from the safetensors header only (tensor names, shapes and metadata), or from the "sd version" set in Forge's Extra Networks metadata editor, and cached in `tags/temp/lora_arch_cache.json` (#6)
- `.pt` and `.ckpt` LoRAs are no longer suggested, since their header cannot be read safely; they still count for the alias rule from v0.2.4 (#6)
- New `Recent, then frequent` frequency sorting and `Number of recently used results listed first` setting (default 3); existing sorting choices keep the same order (#6)
- New `Name (ignore folders)` model sort order (#6)

## v0.2.4 - Hidden-folder LoRAs & training checkpoints

- LoRA/LyCORIS files under hidden folders (names starting with `.`) are listed when Forge Neo's `List the models/files under hidden directories` option is on; preview, info, trigger word and hash lookups find them too. Only folders inside the LoRA directory count as hidden (#5)
- An alias shared by more than one file falls back to the filename stem, matching Forge Neo's rule; the reserved aliases `none` and `Addams` fall back too (#5)
- The "Filename" choice for `When adding to prompt, refer to Lora by` is honoured before a model is loaded (#5)
- Requires Python 3.11 or newer

## v0.2.3 - Wildcard contents fix

- Choosing a wildcard file now shows the lines inside it. Autocomplete triggered by the extension's own inserted text runs immediately again, while typing stays debounced (#4)

## v0.2.2 - ANIMA artist prefix & embedding fixes

- New `Auto-prefix Danbooru artist tags with '@' for ANIMA-based checkpoints` setting (Off/Auto); detects the checkpoint's CivitAI base model by hash, cached locally
- Models whose text encoder has no textual inversion support no longer trigger the "Old webui version or unrecognized model shape" warning; embeddings are listed from the folder silently
- SDXL refiner embeddings are now read from `text_processing_engine_g`
- Folder-scan fallback includes `.safetensors` and matches extensions case-insensitively
- Autocomplete runs immediately on delete so the dropdown stays in sync with the prompt

## v0.2.1 - Mobile backspace fix & mid-prompt LoRA keywords

- Backspace no longer triggers heavy translation handlers, eliminating lag when holding delete on mobile
- Fixed "After LORA/LyCO" trigger word insertion corrupting text when the LoRA token is in the middle of the prompt
- Multi-word tag search — type any word from a tag with underscores (e.g. `towards` → `walking_towards_viewer`)

## v0.2.0 - Smoother typing & mobile support

- Tag search significantly faster thanks to an internal prefix index built on load
- Input debounce tightened to keep up with fast typists without causing frame drops
- Reduced DOM and memory churn during dropdown rendering
- Fixed a mouseover listener leak that could accumulate over long sessions
- Startup no longer blocks typing — the tag index is built in small chunks so the prompt box stays responsive while the extension initializes
- Extension parsers now load in parallel, cutting startup time from ~43s to ~7s on slower machines
- Status indicator dot shows loading / ready / error state directly in the Forge Neo toolbar
- Indexed search can be toggled on/off in Settings → Tag Autocomplete
- Fixed crash when inserting tags containing apostrophes
- Fixed broken bold highlight on tags with special characters

## v0.1.2 - Bug fix batch

- Embedding manual refresh (`tac_forceRefreshEmbeddings`) no longer throws `TypeError` on Forge Neo
- LoRA list always populated from filesystem scan; `lora.available_loras` used only for alias enrichment
- `get_embeddings()` resolves symlinks before `relative_to()` — no more crash with linked embedding folders
- `transaction()` in frequency DB initialises `conn = None` before `try` block — prevents `NameError` on failed DB creation

## v0.1.1 - LoRA alias fix

- LoRA/LyCORIS completion now inserts the alias Forge Neo expects, eliminating token blink
- Respects the "Alias from file" / "Filename" setting in Extra Networks

## v0.1.0 - Forge Neo Baseline

- Full Forge Neo / Gradio 4 compatibility
- Booru tags, initialization, and embedding reload fixed
- CivitAI trigger word lookup with SHA256 cache
- "After LoRA/LyCO" insertion option
