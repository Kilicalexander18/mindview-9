<h1 align="center">Mindview 9 - Mind Mapping and Project Planning on Windows 10/11</h1>

<p align="center"><i>Mindview 9 is a visual planning application that turns scattered notes and task lists into structured mind maps, timelines and calendars. It is used by project managers who need to show schedules to stakeholders, and by students who need to organise research before writing.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0891b2?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Mindview 9 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://kilicalexander18.github.io/mindview-9/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Mindview 9

Mindview 9 is a mind mapping and project planning program from MatchWare, a Danish software company that has been building visual learning and planning tools since the 1990s. Unlike diagramming tools that stop at the drawing, it connects the map to a schedule: every branch can carry dates, durations and dependencies, and the same data can be viewed as a Gantt chart or a calendar without being re-entered. That link between the visual outline and the timeline is what separates it from drawing-only mind map apps.

It was built for Windows desktops where planning work usually lives in several places at once: a document for the plan, a spreadsheet for the task list, and a slide deck for the presentation. Mindview 9 handles MindView, Word, PowerPoint, Excel, PDF and image files on the same machine, and it exports maps and Gantt charts into Word, PowerPoint and Excel so the plan can be handed to people who do not own the software. It runs as an ordinary desktop application and keeps its files in a local project folder, so it sits alongside Office rather than replacing it.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit, current build) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | DirectX 10 capable display, 1280x768 | 1920x1080 display, internet for activation |
| Storage | 1 GB free space | 2 GB free space on an SSD |
| Project size | Maps up to 500 branches | Maps above 500 branches with linked Gantt tasks |

## What It Does

* Draws mind maps from a central topic outward, with branches that can be reordered, recoloured and collapsed.
* Converts any map branch into a task with a start date, duration, owner and dependency.
* Displays the same project as a Gantt chart with critical path highlighting and milestone markers.
* Shows tasks on a month, week or day calendar so deadlines can be checked against real dates.
* Imports Word outlines, Excel task lists and existing MindView files to start a map from work already done.
* Exports finished maps and timelines to Word, PowerPoint, Excel, PDF and image formats.
* Attaches notes, hyperlinks and file references to individual branches for research material.

## Why It's Useful

A plan written as a bullet list in Word is hard to read once it passes a page or two, and it says nothing about when anything happens. Mindview 9 lets you build the list as a map first, where the shape of the argument is visible, then switch to a timeline view and give each item a date. The plan and the schedule stay in one file, so a change to a task date is reflected in the Gantt chart immediately instead of being copied across by hand.

Students researching a topic often end up with a pile of notes, sources and half-formed arguments that never turn into a structure. Building the outline as a mind map forces the hierarchy to become visible early, and notes can be pinned to each branch as the reading progresses. When the map is finished it exports to Word as a structured outline, which becomes the skeleton of the essay without retyping.

Project managers usually have to present to people who do not have the planning tool installed. Exporting the Gantt chart to PowerPoint or the task list to Excel means the audience gets a file they can open, while the source map stays editable on the planner's machine. Dependency lines also flag which tasks will slip if one is delayed, which is difficult to see in a plain task list.

## Getting Started

1. Run the installer from the download page and accept the default install location, then launch Mindview 9 from the Start menu.
2. On the first launch, choose whether to start from a blank map, a built-in template, or an existing Word or Excel outline.
3. Open File > Options > Save and set the default project folder to a location you back up regularly.
4. Type the main topic in the centre node, then press Tab to add the first branch and Enter to add a sibling branch.
5. Switch to the Gantt view with the view tabs above the canvas and give one branch a start date and duration to confirm the timeline is linked to the map.

## Common Tasks

**Turn a research outline into a mind map.** Open File > Import and select a Word document with heading styles, and Mindview 9 maps each heading level to a branch level. Add notes to individual branches as you read, then export the finished map to Word to start the draft.

**Build a project schedule from a map.** Switch to the Gantt tab, right-click a branch and choose Convert to Task, then set the start date and duration in the task panel. Drag from the end of one task bar to the start of another to create a dependency, and the critical path is highlighted automatically.

**Export a timeline for a stakeholder meeting.** Open File > Export, choose PowerPoint or PDF, and pick the Gantt view in the export dialog. The result is a static file the audience can open without Mindview 9 installed.

**Check deadlines on a calendar.** Click the Calendar view tab and choose month or week scale, and every dated task appears on its due date. Use this view to spot tasks that fall on the same day before committing to the schedule.

## FAQ

### Can Mindview 9 open files created in earlier MindView versions?

Yes, it opens MindView 5 through 8 files directly, and the import dialog offers to upgrade the file format. Files saved in the version 9 format cannot be opened by older releases, so keep a copy of the original if colleagues are still on version 8.

### Does the Gantt chart update when I change a task in the map?

Yes, the map and the Gantt chart are two views of the same project data. Editing a task's dates or dependencies in either view updates the other, and the critical path recalculates as soon as a change is made.

### Can I share a map with someone who does not have Mindview 9?

Export the map to Word, PowerPoint, Excel, PDF or an image format from the File > Export menu. Those files open in the corresponding Office application or any PDF reader, and the recipient does not need a Mindview licence.

### What happens to my project files if I stop using the software?

Project files are stored as .mvdx documents in the folder you choose during setup, and they remain on your disk after uninstalling. Reinstalling Mindview 9 or opening the file on another licensed machine restores full access to the map and its schedule.

## Notes

Mindview and MindView are trademarks of MatchWare A/S. Windows, Word, PowerPoint and Excel are trademarks of Microsoft Corporation. This page describes Mindview 9 for Windows 10 and Windows 11 and is not affiliated with MatchWare.