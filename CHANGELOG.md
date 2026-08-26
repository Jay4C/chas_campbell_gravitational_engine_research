# Changelog

All notable changes to the Chas Campbell Gravitational Engine research
project are documented in this file.

The project follows a versioned development history using Git tags.

---

## [v0.3] — 2026-08-27

### Added

- Expanded the theoretical research document.
- Added the complete research discussion chapter.
- Added the complete conclusion chapter.
- Extended the theoretical treatment of:
  - gravitational energy;
  - rotational dynamics;
  - flywheel energy storage;
  - motor-generator conversion;
  - complete-cycle energy accounting;
  - numerical simulation requirements;
  - energy losses;
  - parameter sensitivity;
  - experimental validation.
- Added a structured research journal README.
- Established a methodology for separating:
  - established physical principles;
  - mathematical assumptions;
  - hypotheses;
  - numerical results;
  - experimental observations;
  - conclusions.

### Changed

- The research document was expanded from a basic architectural
  description into a structured theoretical research framework.
- The conclusion now explicitly treats net energy production as a
  hypothesis requiring validation rather than as an assumed result.
- The discussion now emphasizes complete-cycle energy accounting and
  conservation of energy.

### Project Structure

The project now includes dedicated areas for:

- formal research paper;
- Python source code;
- raw and processed data;
- simulation results;
- research notes;
- research journal.

---

## [v0.2] — 2026-08-26

### Added

- Initial compilable LaTeX research document.
- MiKTeX/pdfLaTeX compilation environment established.
- LaTeX preamble with support for:
  - mathematics;
  - physics notation;
  - SI units;
  - graphics;
  - TikZ;
  - PGFPlots;
  - tables;
  - document geometry;
  - hyperlinks;
  - cross-references.
- Initial research paper structure.
- Table of contents.
- Initial theoretical chapters.
- Dedicated chapter files under `paper/chapters/`.
- LaTeX build artifacts excluded through `.gitignore`.

### Initial Chapters

The following chapters were established:

1. Introduction
2. Theoretical Foundations
3. Assumptions
4. Mathematical Model
5. Gravitational Dynamics
6. Rotational Dynamics
7. Flywheel Model
8. Motor and Generator Model
9. Machine Model
10. Simulations
11. Results
12. Discussion
13. Conclusion

### Validation

- Successful `pdflatex` compilation under MiKTeX 26.5.
- Initial PDF generated successfully.
- Git tag created:

```text
v0.2