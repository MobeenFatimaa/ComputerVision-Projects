# Contributing to ComputerVision-Projects

Thank you for your interest in contributing! Whether you are fixing a bug, improving pose estimation or object detection accuracy, adding a new computer vision project, or enhancing documentation, your contributions are welcome.

---

## Ways to Contribute

- **Report Bugs:** Open an issue with a clear description, steps to reproduce, and any relevant error logs or video specifications (resolution, FPS, orientation).
- **Suggest Enhancements:** Propose improvements to existing pipelines (e.g., smoothing filters, new exercise rules, YOLO model upgrades, or HUD refinements).
- **Add New Projects:** Submit a self-contained computer vision project following the repository structure.
- **Improve Documentation:** Fix typos, clarify setup steps, or add example CLI commands and GIF previews.

---

## Getting Started

1. **Fork the repository** on GitHub.

2. **Clone your fork** locally:

   ```bash
   git clone https://github.com/<your-username>/ComputerVision-Projects.git
   cd ComputerVision-Projects
   ```

3. **Create a new branch** for your changes:

   ```bash
   git checkout -b feature/your-feature-name
   ```

   Use clear prefixes such as `feature/`, `fix/`, `docs/`, or `refactor/`.

---

## Project & Code Guidelines

- **Keep projects self-contained:** Each project lives in its own top-level directory (e.g., `Workout Coach/`, `YOLO-Traffic-Analyzer/`) with its own `README.md`, `requirements.txt`, and source code.
- **Use a virtual environment:** Test your changes inside a clean Python virtual environment before submitting a pull request.
- **Keep the repository lightweight:** Do not commit large raw/output videos, heavy model checkpoints, or virtual environments (`.venv/`). Use short, compressed GIFs (under approximately 5–10 MB) inside an `assets/` folder for README demonstrations.
- **Code style:** Follow PEP 8 conventions, use clear variable and function names, and keep changes focused on a single feature or fix.

---

## Submitting a Pull Request

1. **Stage and commit** your changes with a clear commit message:

   ```bash
   git add .
   git commit -m "feat(workout-coach): improve curl angle smoothing"
   ```

2. **Push your branch** to your fork:

   ```bash
   git push origin feature/your-feature-name
   ```

3. **Open a Pull Request** against the `main` branch of `MobeenFatimaa/ComputerVision-Projects`.

4. **Include the following information** in your PR description:

   - What was changed and why.
   - Which project directory is affected.
   - Screenshots, GIFs, or terminal output showing the test results (if applicable).

---

## License

By contributing to this repository, you agree that your contributions will be licensed under the [MIT License](./LICENSE).
