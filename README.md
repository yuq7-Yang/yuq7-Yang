![Hi, I'm Jade. AI tools, web apps and data.](./jade.svg)

I build **AI tools and web applications** with Python and JavaScript. I like working on problems where the answer depends on what a system can verify. When two data sources disagree, which value should a pipeline keep? When two requests arrive at once, how can a server enforce a shared limit?

I'm also exploring **computer vision**, especially how image resolution affects a model’s ability to detect small objects.

## Selected projects

**[Data Governance ↗](https://github.com/yuq7-Yang/expo-data)** · Data engineering  
A Codex skill for matching records across datasets, resolving conflicting values and tracking the source of each field.

**[Lucky Prize Wheel ↗](https://github.com/yuq7-Yang/Lucky-Prize-Wheel)** · Web development  
A mobile web app that separates client-side animation from server-side random selection and inventory control.

**[Review and Reflection ↗](https://github.com/yuq7-Yang/Review-and-Reflection)** · AI agents  
An agent skill that reconstructs a timeline from local files and logs, then generates structured reports.

**[Small Object Detection ↗](https://github.com/yuq7-Yang/YOLOv11-Based-Small-Object-Detection-System-Demo-for-UAV-Aerial-Images)** · Computer vision · Fork  
A project I’m exploring to understand how a detector can spot objects only a few pixels across in drone images.

<details>
<summary><strong>How the projects work · code and technical notes</strong></summary>

### Data Governance

The [source rules](https://github.com/yuq7-Yang/expo-data/blob/main/references/source-authority.md) define which source to trust for each field. A [Python validator](https://github.com/yuq7-Yang/expo-data/blob/main/scripts/validate_governance.py) checks the release manifest before publication. Personal information stays separate from the published data.

### Lucky Prize Wheel

The [local preview](https://github.com/yuq7-Yang/Lucky-Prize-Wheel/blob/main/preview.html) runs on mock data. In production, the server validates requests and enforces inventory limits across concurrent draws. The [JavaScript client](https://github.com/yuq7-Yang/Lucky-Prize-Wheel/blob/main/wheel.js) animates the result returned by the API.

### Review and Reflection

Codex, Claude Code and Cursor can all read the same `SKILL.md` file. It defines how the agent collects evidence, organizes it by time period and carries unresolved questions into the next report.

### Small Object Detection

This fork pairs YOLOv11 with SAHI, which divides a large image into smaller tiles for detection. A PyQt5 interface displays the results. Credit goes to the [upstream project](https://github.com/OOOHGOD/YOLOv11-Based-Small-Object-Detection-System-Demo-for-UAV-Aerial-Images).

</details>

## Tools I use

![Python](https://img.shields.io/badge/Python-23567A?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=222222)
![HTML5](https://img.shields.io/badge/HTML5-BF421F?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-6437A6?style=flat-square&logo=css&logoColor=white)
![Git](https://img.shields.io/badge/Git-253B3B?style=flat-square&logo=git&logoColor=white)

[All repositories](https://github.com/yuq7-Yang?tab=repositories)
