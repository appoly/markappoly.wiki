# Math and diagrams

## Math with KaTeX

Markappoly renders LaTeX math through KaTeX. Write inline math between single dollar signs and block math between double ones.

Inline math sits in a sentence:

    Euler's identity is $e^{i\pi} + 1 = 0$.

A display block stands on its own:

    $$
    \int_0^\infty e^{-x^2}\,dx = \frac{\sqrt{\pi}}{2}
    $$

The math renders in the preview, and with live formatting on it renders in the editor too, switching back to its source when you put the cursor on it. To insert a math block from the editor, type `/math` on an empty line.

## Diagrams with Mermaid

A fenced code block tagged `mermaid` renders as a diagram instead of code. For example:

    ```mermaid
    graph LR
      A[Write] --> B[Preview]
      B --> C[Export]
    ```

That draws a small flowchart in the preview. In the editor, `/mermaid` inserts a starter diagram. Exports include diagrams too: as SVG in HTML, and as images in Word and Pandoc formats. Mermaid handles flowcharts, sequence diagrams, Gantt charts, and more; the [Mermaid documentation](https://mermaid.js.org) has the full syntax.

Diagrams run with Mermaid's strict security setting, so a diagram can't execute scripts or reach outside the document.
