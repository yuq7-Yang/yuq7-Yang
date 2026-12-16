![Hi, I'm Jade. AI tools, web apps and data.](./jade.svg)

I build software for trade shows. Sometimes that means figuring out which booth number to trust when two exhibitor lists disagree. Sometimes it means making sure two people can’t win the last prize.

On Fridays, I use a different kind of tool. Review and Reflection helps me answer two questions. **What did I actually get done this week, and what should I change next week?**

## Selected projects

**[Expo Data ↗](https://github.com/yuq7-Yang/expo-data)** · Data engineering  
A Codex skill for reconciling exhibitor records across spreadsheets, brochures and websites. Each field keeps a link to its source.

**[Lucky Prize Wheel ↗](https://github.com/yuq7-Yang/Lucky-Prize-Wheel)** · Web development  
A mobile prize draw with separate prize pools for registered buyers and visitors who submit proof of purchase.

**[Review and Reflection ↗](https://github.com/yuq7-Yang/Review-and-Reflection)** · AI agents  
A skill that turns local files and activity logs into weekly, monthly and yearly reviews with concrete next steps.

**[Small Object Detection ↗](https://github.com/yuq7-Yang/YOLOv11-Based-Small-Object-Detection-System-Demo-for-UAV-Aerial-Images)** · Computer vision · Fork  
A project I’m exploring to understand how a detector can spot objects only a few pixels across in drone images.

<details>
<summary><strong>How the projects work · code and technical notes</strong></summary>

### Expo Data

The [source rules](https://github.com/yuq7-Yang/expo-data/blob/main/references/source-authority.md) define which source to trust for each field. A [Python validator](https://github.com/yuq7-Yang/expo-data/blob/main/scripts/validate_governance.py) checks the release manifest before publication. Personal information stays separate from the published data.

### Lucky Prize Wheel

The [local preview](https://github.com/yuq7-Yang/Lucky-Prize-Wheel/blob/main/preview.html) uses sample data. In the live flow, the server verifies eligibility, determines the result and manages prize inventory. The [JavaScript client](https://github.com/yuq7-Yang/Lucky-Prize-Wheel/blob/main/wheel.js) displays the result.

### Review and Reflection

The same skill works across Codex, Claude Code and Cursor. It reconstructs a timeline from local evidence, asks what went wrong and carries open questions into the next review.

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
