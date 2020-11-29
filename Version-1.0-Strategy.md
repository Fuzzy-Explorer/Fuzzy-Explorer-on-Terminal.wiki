- **What is it**: Defining what work items need to happen for v1.0. From here we can determine our work back schedule.
- **Authors**: Shotaro Kataoka
- **Spec Status**: Draft

# 1. Overview

## 1.1 Narrative

## 1.2 What is shipping in v1
- Fuzzy Terminal Explorer: Customizable Explorer working on FZF
- Basic features of Explorer
  - cd, file operations, execute files, preview, jump, QuickAccess
- lsi (file/directory description)
- customize feature: develop & install extensions

## 2. Timeline for v1.0
- 0.0 (start 2020-11/12)
  - basic feature of explorer
- 0.1 - renovation (start 2020-11/17, release 2020-11/29)
  - ~separate extensions (#31,#13)~
  - ~implement install (#6)~
  - ~bash compatible (#25)~
  - ~`config` (#43)~
  - ~cut & paste (#15)~
  - ~quickaccess, jump to $HOME bug fix (#1)~
- 0.2 - enhance basic functions
  - open with (#23)
  - editable resolve.csv (#4)
  - auto resolve, e.g. $USERNAME (#22)
  - prompt view, ommition too long path (#38)
  - paste, confirm overwriting and can renaming (#14)
  - can't open file name including space, bug fix (#35)
- 0.3
  - multiple-selection (#46)

