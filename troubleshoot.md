# Troubleshooting

## The Kaggle notebook is stuck and `dami kaggle start` will not start it

### Symptoms

You bump into at least one of the following issues:
- `kaggle kernels status <your-username>/llm-dami` shows `KernelWorkerStatus.QUEUED` for a long time.
- `dami kaggle start` times out with `⌛ The brain is not ready yet. Check `dami kaggle status`, or the log: kaggle kernels logs <kaggle_username>/llm-dami.`

### Solution

Sometimes the Kaggle cli (what the `dami kaggle` command uses internally) is unreliable and your
notebook(s) get stuck. Unfortunately, this is a problem on Kaggle's side, not something you did
wrong. According to Kaggle, [this is a transient, known issue](https://www.kaggle.com/discussions/general/235779).
Good news: there are several alternatives you can try to work around the issue. Please try the
following approaches in order (try the next one if the previous approach does not work).

1. Run the notebook from the Kaggle UI.
   1. Log in to kaggle through https://www.kaggle.com/account/login.
   1. Click "+ Create" (top left corner) -> Notebook.
   1. Click "File" -> "Import Notebook" -> "GitHub", type `https://github.com/Bilpapster/DaMi/blob/main/src/dami/kaggle/llm_DaMi.ipynb` and click "Import".
   1. In the first code cell of the notebook, update the `NGROK_AUTHTOKEN_FALLBACK` constant with your ngrock authentication key, e.g., `NGROK_AUTHTOKEN_FALLBACK = '123456abcde'`.
   1. On the top menu, click "Run All".
   1. Wait until the notebook reaches the last code cell (please allow up to 10 minutes).
   1. Scroll to the very bottom of the notebook and copy the ngrok tunnel URL that is printed, e.g., `OLLAMA_HOST=https://<numbers_and_letters>.ngrok-free.app`.
   1. Paste this URL to your `.env` file and continue with the rest steps of the assignment.

1. If the issue persists, try with your team-mate's account: Sometimes, Kaggle gets stuck on specific accounts. Try running the `dami kaggle start` command from your team-mate's machine/account.

1. If the issue persists, try the UI alternative from your team-mate's account.

1. At this point, it is very unlikely that the issue persists. In the unlikely case it does, you can run a smaller LLM locally through Ollama:
   1. Make sure you have activated the `dami` virtual environment.
   1. Open the `./src/dami/kaggle/llm_DaMi.ipynb` notebook locally.
   1. In the first code cell of the notebook, change `MODEL = 'qwen3.5:9b'` to `MODEL = 'qwen3.5:0.8b'`.
   1. Run the notebook locally and wait until it reaches the last code cell.
   1. Scroll to the very bottom of the notebook and copy the ngrok tunnel URL that is printed, e.g., `OLLAMA_HOST=https://<numbers_and_letters>.ngrok-free.app`.
   1. Paste this URL to your `.env` file and continue with the rest steps of the assignment.
   1. Update your `.env` file to use `OLLAMA_MODEL=qwen3.5:0.8b`.

1. In the very unlikely case that the issue perists, please send an email to papster or gatmatza at our university domain including the following:
   1. The exact error logs that the `dami kaggle start` command gives you.
   1. The exact error message that you get when trying to run the notebook from the Kaggle UI.
   1. The exact error logs that your team-mate gets when running `dami kaggle start`.
   1. The exact error message that your team-mate gets when trying to run the notebook from the Kaggle UI.
   1. The exact errors that you encounter when trying to run the smaller LLM locally.

## The Kaggle notebook fails due to maximum GPU sessions exceeded.

### Symptom

- A push fails with:

  ```
  ❌ kaggle kernels push failed (HTTP None).
  Kaggle says: Maximum batch GPU session count of 2 reached.
  ```

### Solution

Kaggle lets an account run at most **2 GPU sessions at the same time**. A stuck run of your notebook
(queued or running) still holds one of those slots, even after you've given up on it. Every new push, even
to a different notebook, is refused until a slot is free.

The Kaggle command-line tool cannot stop a running notebook. You have to stop it on kaggle.com.

1. **Free the GPU slots.** On kaggle.com, open **Your Work → Code**, or check the "Active sessions" panel on
   the right of any notebook editor. Stop every running or queued session of `llm-dami`, and close any open
   editor tab for it.

2. **Switch to a copy of the notebook with a different name.** If the old notebook still won't start, give
   up on it. In `.env`, change:

   ```
   KAGGLE_NOTEBOOK=<your-username>/llm-dami
   ```

   to a new name, for example:

   ```
   KAGGLE_NOTEBOOK=<your-username>/llm-dami-2
   ```

   You don't need to create the notebook on kaggle.com first. If no notebook with that name exists,
   `dami kaggle start` creates it as a **private** notebook from the notebook in this repository
   (`src/dami/kaggle/llm_DaMi.ipynb`).

3. **Start it again:**

   ```bash
   dami kaggle start
   ```

   Check that it works with `dami kaggle status`.

### If you work with a partner

Your partner reads your notebook's log through `PARTNER_NOTEBOOK` in their `.env`. After you switch notebooks:

- Share the **new** notebook with them on kaggle.com (Share → add them as a collaborator).
- They change their `.env` to `PARTNER_NOTEBOOK=<your-username>/llm-dami-2`, then run `dami kaggle partner`.

## Grafana or Langfuse do not accept the printed credentials

### Symptoms

- `dami obs up` prints the logins, but Grafana (http://127.0.0.1:3001) or Langfuse (http://127.0.0.1:3000)
  says the user name or password is wrong.
- Langfuse does not open at all: its container keeps restarting.

### Cause

Grafana and Langfuse store their passwords in Docker volumes the **first** time they start, and keep them
after that. If the passwords in your `.env` were created again later (for example after you copied
`.env.example` over your `.env`), the stored ones no longer match the printed ones.

### Solution

Delete the stored data and start again. This deletes all metrics and traces recorded so far.

```bash
dami obs delete          # answer y to confirm
dami obs up --traces
```

Log in with the credentials that `dami obs up` prints now. Langfuse needs about 1-2 minutes for its first start.

If Grafana says the login is "temporarily blocked", you tried too many wrong passwords: wait 5 minutes.

## `runs/` or `workspace/` take too much disk space

### Symptoms

- Your disk is getting full, and `runs/` or `workspace/` are large.
- You find each plot twice: in `workspace/plots/` and in `runs/plots/`.

### Cause

DaMi keeps everything it does, so that you can look at it later:

- `workspace/plots/`: the plots that DaMi's tools create. This is the path DaMi gives you in its answers.
  A plot with the same name (for example `sensors_data.png`) is overwritten by the next one.
- `workspace/results/`: the results of the clustering tools (one CSV file per `result_id`).
- `workspace/duo/`: the journal of Step 5 (the agents' memory across sessions).
- `runs/`: one file per question you ask DaMi (`<run_id>.jsonl`), the exam files (`exam-<tag>-<date-time>.csv` and `.md`),
  and in `runs/plots/` a copy of every plot of every run.

The plots are copied on purpose: because the tools reuse file names, the copy in `runs/plots/` is the only way
to see the plot of an older run. The exam report, the "Exam results" panel and the chat history in the UI show these copies.

Both folders are ignored by git, so they never end up in your repository.

### Solution

Delete what you no longer need. Nothing breaks: DaMi creates the folders again when it needs them.

- `runs/plots/` and old `runs/*.jsonl` files: safe to delete. Old exam reports and older runs in the UI
  then show their answers without plots.
- `workspace/plots/` and `workspace/results/`: safe to delete. DaMi creates new ones the next time it plots or clusters.

Keep these, unless you are sure you don't need them any more:

- `runs/exam-*.csv`: they hold your grades (the `correct` column) and the numbers for your final presentation.
- `workspace/duo/`: the journal of Step 5. To start without memory, use `dami duo reset` instead.

For example, to delete the plot copies and the run files older than 14 days (Linux, macOS):

```bash
rm -rf runs/plots
find runs -name "*.jsonl" -mtime +14 -delete
```
