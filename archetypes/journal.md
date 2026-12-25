---
title: "{{ replace (replaceRE `^\d{4}-\d{2}-\d{2}-` "" .File.ContentBaseName) "-" " " | title }}"
date: {{ .Date }}
topics: []
# thumbnail: "thumb.jpg"
draft: true
---

