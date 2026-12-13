# Wimbee Databricks Workshop - Participant package

Hands-on labs for the workshop *Learning Databricks by building a multi-agent analytics system*.
All data is fictional (company: Northwind Outfitters). You need a browser and your Wimbee account: nothing to install.

## Get started

1. **Copy the package.** In the workspace, go to *Workspace > Shared*, right-click the workshop folder and choose
   *Clone*, into your user folder. Work only in your copy.
2. **Open `labs/`** and start with `lab01_workspace`.
3. **Attach compute.** In each notebook, click *Connect* (top right) and choose **Serverless**.
4. **Run the labs in order**, from Lab 1 to Lab 9. Run cells from top to bottom with **Shift + Enter**.
5. **Your schema.** Your tables are created in `wimbee_dbx_workshop.<your_name>`. The exact name is printed by the
   first cell of every lab.

## What is in this package

```
wimbee_databricks_workshop/
├── labs/                  Your notebooks (Labs 1-9 and 6b). Complete the cells marked # TODO
├── solutions/             Complete versions of the same notebooks, cell for cell
├── pipeline/              Notebooks used by the Job and the declarative pipeline you create in Lab 6
├── demo/                  Notebook for the live Unity Catalog demo
├── evaluation/            eval_set.json: the questions used to evaluate the assistant in Lab 9
├── src/workshop/          Python package used by every notebook (settings, tools, agents, checks)
│   ├── prompt_files/      One Markdown file per agent prompt
│   └── sql/               One file per Unity Catalog tool function
├── guides/                Participant handout (agenda, lab list, PySpark cheat sheet)
├── workshop.toml          Workshop settings (catalog, models, endpoints)
└── requirements.txt       Library versions installed by Labs 7-9
```

## The labs

| Lab | You build | Databricks components |
| --- | --- | --- |
| 1 | First notebook, SQL, files, the Assistant | Workspace, serverless, Databricks Assistant |
| 2 | A 30-million-row table and Bronze tables | Spark, PySpark, Auto Loader |
| 3 | Silver and Gold tables, MERGE, clustering | Delta Lake |
| 4 | Four analytics tools | PySpark, Unity Catalog functions |
| 5 | Comments, grants, lineage | Unity Catalog |
| 6 | A Job and a declarative pipeline | Lakeflow Jobs, Declarative Pipelines |
| 6b | A dashboard and a Genie space | SQL warehouses, AI/BI dashboards, Genie |
| 7 | The knowledge agent | AI Search, Model APIs, AI Functions |
| 8 | The data analyst agent and the supervisor | Agent loop, tool calling, MLflow Tracing |
| 9 | An evaluation of the whole system | MLflow Evaluation |

## Tips

* **Check your work.** Every lab ends with `ws.check_lab(n)`. Each line should start with a green check mark.
* **Stuck on a cell?** Open the same notebook in `solutions/`, or ask Databricks Assistant (Ctrl/Cmd + I).
* **Behind?** At the top of the next lab, uncomment `ws.restore_checkpoint(n)`. It copies the reference tables of the
  earlier labs into your schema, so you can continue from there.
* **Edited a file in `src/workshop/`** (for example a prompt in `prompt_files/`)? Restart Python
  (*Run > Restart Python*) so the notebook picks up the change.
* **A `PERMISSION_DENIED` error** is often expected (Lab 5 and the Unity Catalog demo show it on purpose). If it
  appears elsewhere, tell the facilitator.
* **Do not edit `workshop.toml`.** It is shared by every notebook, the Job, the pipeline and the agents.
* **Do not move folders.** The notebooks find the package from their position (`labs/` and `solutions/` must stay
  next to `src/`).

## After the workshop

Your copy of the notebooks stays in your user folder. The shared data and the AI Search endpoint are cleaned up after
the workshop, so some labs may stop running. To keep learning, see
[docs.databricks.com](https://docs.databricks.com), [databricks.com/learn](https://www.databricks.com/learn) and
[mlflow.org](https://mlflow.org).
