---
title: "Bash-only lost with Qwen4-35B-A3B"
description: "I reran ten bash-only coding tasks with Qwen4-35B-A3B. In my Oh My Pi setup, bash-only used more tokens, took longer, and passed fewer runs."
date: "2026-12-25"
tags: ["AI", "Coding agents", "Benchmarks"]
draft: false
---

I've been using [Oh My Pi](https://omp.sh) a lot more lately because the workflow is efficient. [Prewalk](https://github.com/can1357/oh-my-pi/blob/main/docs/prewalk.md) lets me plan on one model and hand implementation to a faster one; [model roles](https://github.com/can1357/oh-my-pi/blob/main/docs/models.md#role-aliases-and-settings) let me assign different-sized models to different work. It also has a built-in [`judge` role](https://github.com/can1357/oh-my-pi/blob/main/docs/models.md#role-aliases-and-settings) and [advisor reviews](https://github.com/can1357/oh-my-pi/blob/main/docs/advisor-watchdog.md). I'm trying Qwen4-35B-A3B as my bulk-work model to see whether it can replace GPT-6 Luna for more of my day-to-day coding.

A [recent ytimesy benchmark](https://ytimesy.com/blog/bash-only) found that four models used fewer input tokens when their coding agents had only `bash` instead of `read`, `write`, `edit`, and `bash`. I tried the same ten task fixtures with Qwen4.

## What I ran

Each of the ten tasks ran three times with four tools (`read`, `write`, `edit`, `bash`) and three times with `bash` alone: 60 runs total. I used Qwen4-35B-A3B at medium reasoning effort. The task prompts and hidden verifiers came from the [benchmark task generator](https://github.com/y-times-y/ytimesy/blob/main/evals/bash-only/make_tasks.py); each run got an isolated workspace.

## Results

| | Four tools | Bash only |
| --- | ---: | ---: |
| Passed | **29/30** | **26/30** |
| Mean input tokens per run | 86,220 | 96,750 |
| Mean agent steps | 9.87 | 10.93 |
| Mean wall time per run | 42.9 s | 50.4 s |
| Mean cost per run | $0.0028 | $0.0033 |

Here, bash-only used **12.2% more input tokens**, took **17.5% longer**, and cost **18.2% more**. It also passed three fewer runs. With four tools available, Qwen made 69 `read`, 38 `edit`, and 12 `write` calls alongside 205 `bash` calls. With bash alone, it made 306 `bash` calls.
