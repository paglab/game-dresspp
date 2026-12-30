<p>
  <a href="https://game-dresspp.paglab.org/"><img src="assets/field-flight-logo.svg" alt="Field Flight logo" width="64" height="64"></a>&nbsp;&nbsp;<a href="https://paglab.org/"><img src="assets/paglab-logo.png" alt="TUM Precision Agriculture Lab logo" width="64" height="64"></a>
</p>

# Field Flight · DRESSPP

An interactive browser-based drone phenotyping game developed as a hands-on companion to the online book [**Drone Remote Sensing for Plant Phenotyping (DRESSPP)**](https://book-dresspp.paglab.org/) by the [Precision Agriculture Lab (TUM)](https://paglab.org/).

## Links

- **Play the game:** [game-dresspp.paglab.org](https://game-dresspp.paglab.org/)
- **GitHub Pages mirror:** [paglab.github.io/game-dresspp](https://paglab.github.io/game-dresspp/)
- **Companion online book (DRESSPP):** [book-dresspp.paglab.org](https://book-dresspp.paglab.org/)
- **Lab website:** [paglab.org](https://paglab.org/)

## Connection to the DRESSPP Book

[*Drone Remote Sensing for Plant Phenotyping*](https://book-dresspp.paglab.org/) introduces how UAV imagery is turned from raw optical and canopy signals into quantitative plant traits and breeding or management decisions. **Field Flight** lets students practice those core ideas interactively in the browser—planning and flying a drone survey over a wheat field trial, mapping plots, inspecting green cover, and comparing varieties—without needing specialized software or an account.

## Structure & Hosting

- `index.html` — self-contained single-file web game (no build step required; opens directly in any modern browser).
- `assets/` — README logos for Field Flight and the TUM Precision Agriculture Lab.
- Pushes to `main` automatically deploy to [game-dresspp.paglab.org](https://game-dresspp.paglab.org/) and [paglab.github.io/game-dresspp](https://paglab.github.io/game-dresspp/).

## Contributing

Contributions, bug reports, and teaching ideas from students, instructors, and researchers are welcome.

1. **Report bugs or suggest ideas:** Open an [issue](https://github.com/paglab/game-dresspp/issues) describing the browser/device, what happened, or the phenotyping concept you would like to add.
2. **Submit changes:** Fork the repository, create a branch for your change, and open a pull request targeting `main`.

**Guidelines:**

- Keep the game self-contained in `index.html` (no required build step, external runtime dependencies, or login).
- Test locally by opening `index.html` directly in a modern browser (checking both desktop and mobile viewports when editing layout or controls).
- Every pull request runs an automated **Game Smoke Test** (desktop and mobile browser check) that must pass before merging.
- Keep pull requests focused and include a short summary of what changed and how you tested it.
- Pull requests are reviewed before merging; changes merged into `main` are automatically deployed to [game-dresspp.paglab.org](https://game-dresspp.paglab.org/) and [paglab.github.io/game-dresspp](https://paglab.github.io/game-dresspp/).

## License

This game repository is released under the [MIT License](LICENSE) © 2026 Kang Yu, Precision Agriculture Lab (TUM).

The companion online book [*Drone Remote Sensing for Plant Phenotyping* (DRESSPP)](https://book-dresspp.paglab.org/) is copyrighted separately; please refer to the book website for its terms.