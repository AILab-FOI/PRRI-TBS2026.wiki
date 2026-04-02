# GAME DESIGN DOCUMENT v0.1 | 25.03.2026.
> Academic project | Battle for Wesnoth Add-on
 
---
 
# GAME DESIGN DOCUMENT
## Battle for Wesnoth Add-on — *Slavic chronicles*
 
| | |
|---|---|
| **Date** | 25.03.2026. |
| **Version** | v0.1 |
| **Status** | In development |
 
---
 
## 1. Team and Project
 
### 1.1 Project Information
 
| Field | Details |
|---|---|
| **Game Title** | *Slavic chronicles* |
| **Genre** | Turn-based strategy (Wesnoth Add-on) |
| **Platform** | Windows, Linux |
| **Engine** | Wesnoth Engine (WML) |
| **Date** | 25.03.2026. |
| **GDD Version** | v0.1 |
 
### 1.2 Team Members
 
| Name | Role |
|---|---|
| Domagoj Milić | Project Lead / Sound design |
| Marin Prusac | Programmer / Game testing |
| Andrej Jurišić | Programmer / Game testing |
| Josip Šarić | Programmer / Sound design|
| Marino Barnjak | Programmer / Game testing |
| Leo Šmerek | Designer / Sound design|
| Lovro Horvat | Designer / Sound design|
| Petar Jonjić | Designer / Game testing |
 
---
 
## 2. Table of Contents
 
> **Note:** The table of contents will be automatically generated in the final version of the document.
 
---
 
## 3. Summary
 
### 3.1 Game Concept
 
*Slavenska kronika* is a turn-based strategy campaign developed as an add-on for *The Battle for Wesnoth*. The player takes on the role of Kraljević Marko, a legendary Slavic hero, and together with the Jagari liberates five regions of historical Croatia from mythological evils — the Witch, Krampus, the Black Man, Markulesa, and Baba Yaga. Each region brings unique enemies and atmosphere.
 
### 3.2 Key Features
 
- Combination of authentic Croatian history and Slavic mythology
- Narrative-driven campaign within the existing Wesnoth engine
- Focus on atmosphere, story, and historical context
- Custom visual style within the pixel-art aesthetics of the Wesnoth game
 
### 3.3 Target Audience
 
- Strategy game players (existing Wesnoth community)
- Fans of history, mythology, and fantasy settings
- Students and the academic community (primarily an academic project)
 
---
 
## 4. Gameplay
 
### 4.1 Core Mechanics
 
The game uses all the fundamental Wesnoth engine mechanics without core modifications:
 
- Turn-based combat on a hexagonal grid
- Unit recruitment and management
- Gold and village management as resources
- Day/night cycle affecting combat advantages
- Scripted events within WML scenarios
 
### 4.2 Progression
 
The campaign consists of 5 to 6 linearly connected scenarios:
 
- Linear progression without story branching
- Player retains units and experience between scenarios
- Gradual increase in difficulty throughout the campaign
 
> **Note:** Scenario development is planned between weeks 5 and 10 of development.
 
### 4.3 Challenges and Rewards
 
**Challenges**
- Progressively stronger enemies
- Limited resources and economy management
- Specific objectives and victory conditions per scenario
 
**Rewards**
- Unit experience and level-up progression
- Availability of new unit types
- Narrative progression and story development
 
### 4.4 User Interface (UI/UX)
 
- Standard Wesnoth UI is used without modifications
- Mouse-only controls
- Mission objectives and game status clearly displayed at all times

## 5. Story and Setting

### 5.1 Narrative

The story follows Prince Marko, a legendary hero of Slavic folklore, who sets out on a campaign across the regions of historical Croatia together with his Jagari. Each region is plagued by a different mythological evil — from the Witch of the Republic of Dubrovnik to Baba Yaga ruling over Central Croatia.

The player must liberate all regions and defeat each mythological creature to restore peace to the land.

### 5.2 Player and Allies
- Hero: Prince Marko — legendary protagonist of Slavic mythology
- Units: Jagari — loyal player-controlled units throughout the campaign

### 5.3 Regions and Enemies

The campaign is divided into five regions, each with a unique main enemy and supporting units:

Region | Main Enemy | Enemy Units
-- | -- | --
Republic of Dubrovnik | Witch | Headless Friar
Dalmatia | Krampus | Djinn Army
Istria | Black Man | Vampire
Slavonia | Markulesa | Lantern Spirit
Central Croatia | Baba Yaga | Baji

### 5.4 World Setting

The game takes place in a fictional but historically inspired environment, featuring diverse regional locations:

- Republic of Dubrovnik — coastal city-state, dark walls and narrow streets
- Dalmatia — rocky coastline, islands, and mountain passes
- Istria — densely forested peninsula with ancient fortresses
- Slavonia — flatlands, rivers, and dense vegetation
- Central Croatia — heart of the kingdom, mountains and old forests

## 6. Visual Design

### 6.1 Visual Style
- Pixel-art aesthetic consistent with the original Wesnoth style
- Darker fantasy atmosphere with strong contrasts
- Historically inspired environmental and equipment design

### 6.2 Character Design

Character | Description
-- | --
Prince Marko | Heroic protagonist, Slavic warrior with distinctive equipment
Jagari | Player units — hunters and warriors in traditional style
Witch | Dark figure with Slavic folklore elements (Dubrovnik)
Krampus | Horned demonic creature, winter aesthetic (Dalmatia)
Black Man | Mysterious shadow in human form (Istria)
Markulesa | Black knight on a black horse (Slavonia)
Baba Yaga | Old witch from Slavic mythology (Central Croatia)
Headless Friar | Supernatural headless monk (Dubrovnik)
Vampire | Classic Slavic vampire (Istria)
Lantern Spirit | Ghost carrying a lantern (Slavonia)
Djinn Army | Giant mythical soldiers (Dalmatia)
Baji | Mystical creatures serving Baba Yaga (Central Croatia)

### 6.3 Environment Design
- Mountain and canyon terrain
- Forest and swamp environments
- Fortresses, cities, and rural villages

## 7. Sound and Music

### 7.1 Sound Effects
- Combat and weapon clash sounds
- Ambient sounds (wind, forest, water)
- Magic and supernatural effects

### 7.2 Music

The soundtrack is ambient and orchestral, adapted to the context:

- Battle music — dynamic and tense
- Exploration music — calm, Slavic atmosphere
- Tension music — dramatic orchestral themes

## 8. Technical Overview

### 8.1 Technologies

- Engine: Wesnoth Engine (WML — Wesnoth Markup Language)
- Platform: Windows, Linux
- Version Control: Git (GitHub repository)
- Tools: Open-source (no financial cost)

### 8.2 System Requirements

The project uses the standard system requirements of Battle for Wesnoth without additional specifications.

# 9. Development Plan

## 9.1 Milestones

| Timeframe | Activity              |
| --------- | --------------------- |
| Week 2–6  | Planning and research |
| Week 3–12 | GDD development       |
| Week 4–8  | Prototype development |
| Week 5–10 | Scenario creation     |
| Week 6–11 | Implementation        |
| Week 12   | Final release         |

---

## 9.2 Budget

* No financial costs are involved
* The project relies entirely on open-source and free tools
* Team members contribute voluntarily as part of an academic project

---

## 9.3 Risk Analysis

| Risk               | Mitigation                                                  |
| ------------------ | ----------------------------------------------------------- |
| Development delays | Weekly team meetings and progress tracking                  |
| Technical issues   | Use of Git version control and regular backups              |
| Poor communication | Clearly defined communication channels and responsibilities |
| Data loss          | Cloud and local backups                                     |

---

# 10. Marketing and Distribution

## 10.1 Distribution and Presentation

* Release on itch.io
* Public GitHub repository
* Presentation within the academic program

---

## 10.2 Monetization

This project is developed strictly for academic purposes.

* No monetization is planned
* The game will be freely available

---

# 11. Appendices

## 11.1 References

* Croatian medieval history
* Slavic mythology and folklore
* Existing Wesnoth campaigns
* Wesnoth Markup Language (WML) documentation

---

## 11.2 Licenses and Assets

| Asset Type     | License                             |
| -------------- | ----------------------------------- |
| Wesnoth Engine | GNU General Public License (GPL)    |
| Visual assets  | Open-source / Creative Commons (CC) |
| Sound assets   | Open-source / CC licensed           |

---

## 11.3 Glossary

| Term     | Description                                                  |
| -------- | ------------------------------------------------------------ |
| WML      | Wesnoth Markup Language — scripting language used in Wesnoth |
| Add-on   | User-created content added to the base game                  |
| Scenario | A mission or level within a campaign                         |
| Level-up | Unit progression to a higher level                           |

---

## 11.4 Change Log

| Version | Date       | Description         |
| ------- | ---------- | ------------------- |
| v0.1    | 25.03.2026 | Initial GDD version |