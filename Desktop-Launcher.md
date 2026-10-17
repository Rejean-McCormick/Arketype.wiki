# Desktop Launcher

Arketype 1.6.0 ships a single Windows desktop entrypoint: **`Lancer_Arketype.pyw`**. Double-click it after extracting the whole repository. It requires Python 3.10+ and Tkinter, works offline, and uses the **original supplied SVG** (`assets/logo-k.svg`) and a derived Tkinter PNG (`assets/logo-k-ui.png`), with brand color `#1E6864`. The source SVG is preserved byte-for-byte in the 1.6.0 application archive.

## Four screens, three workflows

- **Home:** a clear starting screen, with links to the three work areas.
- **Catalogue:** a searchable list of all 19 archetypes and 21 use-case profiles, with family/pattern filters. Select an entry to inspect its description; choose **Use selected archetype** to prefill the creation form. **Open full visual catalogue** opens the included HTML with its situated diagrams.
- **Create Kristal:** human-readable archetype names, relevant design-only assemblies, slug, title and parent directory; **Preview** checks the intended plan without writing; **Create Kristal** creates a neutral local workspace with its own identity; the v11-ready authoring option, if selected, does not enable strict v11 automatically.
- **Developer Ops:** a local console for approved Arketype CLI and test commands, with output logs and a command history. It does not offer an arbitrary operating-system shell.

## Usage boundaries

No UI action publishes, synchronizes, activates, or authorizes an operational response. All composition recipes remain design-only. A workspace starts with no canonical domain content. GUI operations are local; the 1.6.0 validation exercised a Linux virtual display and checked the logo assets. A native Windows machine test remains outstanding.

**Next:** [Developer Ops](Developer-Ops) · [Working with Templates](Working-with-Templates) · [Visual Grammar](Visual-Grammar)
