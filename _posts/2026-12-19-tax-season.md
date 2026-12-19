---
layout: post
title: "tenforty: a command-line tax preparer"
author: Juno
description: "tenforty is a free, open-source Python program that prepares federal and California returns from YAML inputs, tests itself against Excel1040, and emits printable PDFs."
tags: taxes python open-source california
---

Tax season is almost here again. I feel strongly that the United States should make doing taxes as easy as possible, but regulatory capture means many people have to pay tax preparers to do their taxes. Worse, it's easy to make mistakes as a self-preparer (as I found out the hard way recently).

<!--more-->

Inspired by Glenn Reeves, who distributes a really great free-as-in-beer spreadsheet for doing one's 1040 ([Excel1040](https://sites.google.com/view/incometaxspreadsheet/home)), I decided to make my own effort at producing a command line program with YAML inputs. It's rather uncreatively called [tenforty](https://github.com/translunar/tenforty), is written in Python, and tests itself against Glenn's spreadsheet using LibreOffice.

It has somewhat different coverage from Excel1040, however: fewer features for federal taxes but more for California taxes. It also supports basic single-member LLC filings. It even emits PDFs for you to print out and mail. You can see a full list of features in the [README](https://github.com/translunar/tenforty/blob/main/README.md).

> **Note:** I am not a professional tax preparer, nor am I an accountant. This is experimental software, and I check all the calculations by hand before submitting my own taxes — and I suggest you do so as well.

I'll add the 2026 tax-year forms as soon as they're available, or you can do it yourself with the included `/add-tax-year` skill (and please submit a pull request if you do).

If you're looking for a more user-friendly experience, I suggest FreeTaxUSA.com (which somehow I never knew about until I started working on my own software).