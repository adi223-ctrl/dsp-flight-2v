# Start here - final project package

This version replaces the earlier Improved ZIP. The first-champion error, MLflow
integer/string API mismatch and 10,010-row backlog failure are repaired and covered
by real HTTP lifecycle regression checks. The sample model, data partitions, five
demo fixtures, source code, CI/CD and guides are included.

1. Extract the entire folder. Read README.md and VERIFICATION.md.
2. Run `python scripts/setup_env.py`; configure both Teams webhook URLs in .env.
   Random URL-safe passwords/keys are generated and never printed.
   On Linux set AIRFLOW_UID from id -u. Do not commit secrets.
3. Run `docker compose config --quiet`, then `docker compose up --build -d`.
   This version uses a new Compose project name, flight-delay-final, so old project
   volumes are not silently reused. Do not delete old volumes you need.
4. Run `python scripts/check_stack.py`, then follow docs/MANUAL_TEST_GUIDE.md.
   A healthy container is only the first step: verify actual messages and reports.
5. Review team/ tasks with Navya, Siddharth and Aditya. The planned workload is
   balanced at about 20 hours each, with easier configuration/QA tasks for Navya.
6. Complete docs/SUBMISSION_CHECKLIST.md, update docs/defense_content.json with
   actual live acceptance and contributions, and regenerate the two-slide PDF.

The code and local regression evidence are supplied. The instructor still needs a
working main-branch demonstration, real GitHub link/Release, actual Teams delivery,
populated dashboards and a prepared team. No grade can be certified from a ZIP.
