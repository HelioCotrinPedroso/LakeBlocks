# LakeBlocks

**[Play LakeBlocks](https://heliocotrinpedroso.github.io/LakeBlocks/)**

**Practice data engineering by playing.** A free browser game about building, fixing and studying data platforms on Databricks.

![LakeBlocks: a Databricks architecture board with its load time, bottleneck and cost](preview.png)

## What you can do

- **Fix production tickets.** A business area complains, you read the evidence, change the architecture and deploy the fix. Skew, spill, small files, late data, exposed personal data and more.
- **Build 7 architectures.** Medallion, real time, machine learning, RAG, MCP, agents and data mesh. Every block writes its own PySpark, SQL or YAML.
- **Know each component.** Every block explains what it does, when to use it, when to avoid it and what each setting changes, with links to the official documentation. A glossary covers the terms along the way.
- **Weigh the cost.** Set the data volume, the peaks and the DBU prices, and see what each choice does to the monthly bill, the load time and the data age. Compare two options and copy the defense.
- **Organize files.** 9 lessons on where each file lives, when to use year and month folders, late and corrected files, and reprocessing a single day, with a simulated file system and pipeline.
- **Practice Git.** 8 lessons with a simulated Git and GitHub, and a commit graph that changes at every command: branches, pull requests, conflicts, revert and hotfixes. Visual Git animates 19 operations and 6 stories, such as merge versus rebase.
- **Learn bundles.** 13 lessons on Declarative Automation Bundles (formerly Databricks Asset Bundles), with a YAML editor and a simulated CLI.
- **Make it stick.** Daily practice of ten questions with spaced repetition and a map of the components you know.
- **Study for the exam.** Lessons, code exercises and 164 questions covering the 33 objectives of the Data Engineer Associate exam guide.
- **Share what you solved.** Each solution becomes a report with an image and a ready post.

Available in English and Portuguese, in light and dark themes.

## How it works

LakeBlocks is a single HTML file with no build step and no server. Your progress stays in your browser, and you can download a copy and restore it elsewhere.

To run it locally, download `index.html` and open it.

## What it is not

The platform is simulated: no code runs on Databricks, and the metrics are illustrative. The cost simulator is a model for comparing options, not a quote. The questions are original study material, not questions from the official exam. Check the [Databricks documentation](https://docs.databricks.com) before using any generated code.

## Feedback

Found a mistake, or have a production problem that should become a ticket? Open an issue.

## Author

Created by **Hélio Pedroso**, Data Engineer. [LinkedIn](https://www.linkedin.com/in/helio-cotrin/)

If LakeBlocks helped you, share it and mention me. That is how it reaches more people.

---

Independent study project, not affiliated with or endorsed by Databricks. Third-party licenses are in [THIRD_PARTY.md](THIRD_PARTY.md).
