Here is a quick, simple **Apache Pig** run using `/user/maria_dev/ai_jobs/ai_jobs_market_2025_2026.csv` in HDFS to summarize job count and average salary by `job_category`.

### Step-by-Step: Simple Pig Job

1. **Open your terminal** (`10.118.198.188:4200`) and create a clean Pig script `ai_jobs_summary.pig` that reads from `/user/maria_dev/ai_jobs/ai_jobs_market_2025_2026.csv` in HDFS:
```bash
cat << 'EOF' > ai_jobs_summary.pig
raw_jobs = LOAD '/user/maria_dev/ai_jobs/ai_jobs_market_2025_2026.csv' USING PigStorage(',') AS (job_id:chararray, job_title:chararray, job_category:chararray, experience_level:chararray, years_of_experience:chararray, education_required:chararray, annual_salary_usd:chararray, salary_min_usd:chararray, salary_max_usd:chararray, city:chararray, country:chararray, remote_work:chararray, company_size:chararray, industry:chararray, required_skills:chararray, ai_salary_premium_pct:chararray, demand_score:chararray, demand_growth_yoy_pct:chararray, benefits_score_10:chararray, posting_year:chararray, posting_month:chararray, is_senior:chararray, is_remote_friendly:chararray, is_llm_role:chararray, salary_tier:chararray);
no_header = FILTER raw_jobs BY job_id != 'job_id' AND job_category IS NOT NULL;
grouped_cat = GROUP no_header BY job_category;
cat_summary = FOREACH grouped_cat GENERATE group AS job_category, COUNT(no_header) AS job_count, AVG((double)no_header.annual_salary_usd) AS avg_salary;
STORE cat_summary INTO '/user/maria_dev/ai_jobs_pig_out' USING PigStorage(',');
EOF

```


2. **Remove any old output folder and run Pig:**
```bash
hdfs dfs -rm -r -f /user/maria_dev/ai_jobs_pig_out
pig ai_jobs_summary.pig

```


3. **Verify the output in HDFS and take your screenshot** (with your browser IP `10.118.198.188` visible):
```bash
hdfs dfs -ls /user/maria_dev/ai_jobs_pig_out
hdfs dfs -cat /user/maria_dev/ai_jobs_pig_out/part*

```



---

Confirm once the Pig job finishes and you see the `part*` output (or let me know if it stalls/errors), and I will wait for your confirmation before moving on to **Apache Zeppelin** (`ai_jobs_notebook`).