# my-new-project
Building AI Course Project
# **Project: Vastu – Design Your Dream Home**

I suggest creating an open-source GitHub project called **VastuHome – Indian Traditional Home Design Assistant**.

The objective is to allow anyone to design their dream house by entering plot dimensions, selecting the number of rooms, choosing directions and applying traditional Indian Vastu Shastra principles.

The project can combine three things:

1. **House planning:** Design a house according to plot dimensions, room requirements and floor plans.
2. **Vastu intelligence:** Suggest room positions, entrances, kitchen, bedrooms, toilets, water sources and other features according to traditional Vastu principles.
3. **Interactive visualization:** Display a 2D house layout and explain why a particular placement is recommended.

[Online Compass | Live and Free Compass to Find North Direction](https://images.openai.com/static-rsc-4/T3UIJbz5jA9pUVRYffUKogCKXuhrFOqxgAOjXIbjRuFbTYxzLTg1ME-z5hK2UA8cqK7zJC8T_hxrDc0b6tyzaZ0gHWWeSBwCPQXL77Xy0TPMFrX5KzxIADIU4SpUvzHgHm1KeP5zJf1ITwzlXhodM6Bq7KMsqgbyJlw0f0Q2BXU?purpose=inline)

[Stunning 2 Bedroom House Plan](https://images.openai.com/static-rsc-4/3lGkd6NvSMOCOc397T8M-vjw7mjliHJ64tiwX-yjlfU9Dspj9Q9bVKaCflQ78qfthYj-ZB4o25lMApNd1idVSHVhx0BPKVeF1b4nBBauZ_OYmmMxSc3DWGt6zK64OkNe3sCtdDLDziXB3_W_MTMubU9l3iW2tmmeOMe8etN6MfM?purpose=inline)

14

Conceptual visual references for the proposed project.

## **1. Proposed GitHub project structure**

Repository name: `vastu-home-planner`

Suggested structure:

```
vastu-home-planner/
│
├── README.md
├── LICENSE
├── requirements.txt
│
├── data/
│   ├── vastu_rules.json
│   ├── directions.json
│   ├── room_preferences.json
│   ├── plot_examples.json
│   └── references.json
│
├── src/
│   ├── app.py
│   ├── vastu_engine.py
│   ├── house_planner.py
│   ├── floor_plan.py
│   └── recommendation.py
│
├── assets/
│   ├── images/
│   └── icons/
│
├── tests/
│   └── test_vastu_rules.py
│
└── docs/
    ├── vastu_principles.md
    ├── data_sources.md
    └── architecture.md
```

## **2. Where can we get raw data?**

This is one of the most important parts of the project. I recommend combining historical Vastu literature, modern architectural data and manually verified rules.

| Data source                                                                                                                    | What you can obtain                              | Usage                            |
| ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------ | -------------------------------- |
| [IGNCA](https://ignca.gov.in/?utm_source=chatgpt.com)                                                                          | Indian traditional architecture literature       | Historical Vastu principles      |
| [Manasara](https://www.wisdomlib.org/hinduism/book/manasara-english-translation?utm_source=chatgpt.com)                        | English translation of an architectural text     | Room planning and measurements   |
| [Vastu Shastra research](https://pustakalaya-org.github.io/vol16_vastu/chapter02_vastu_principles.html?utm_source=chatgpt.com) | Textual and regional Vastu principles            | Rule extraction                  |
| [OpenStreetMap](https://www.openstreetmap.org/?utm_source=chatgpt.com)                                                         | Roads, building footprints and geographical data | Site and surroundings            |
| [GOBS India](https://gobs.aeee.in/get-data?utm_source=chatgpt.com)                                                             | Indian building-level data                       | Building dimensions and patterns |

Some important traditional texts to investigate:

- Brihat Samhita – Varahamihira.
- Mayamata – traditional architectural planning.
- Manasara – architectural measurements and layouts.
- Samarangana Sutradhara – attributed to King Bhoja.
- Aparajitaprccha – Western Indian architectural traditions.

The IGNCA-hosted Mayamata material and CBSE's architecture survey are useful starting points for research.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://ignca.gov.in\&sz=32)

IGNCA+2



**Important:** Don't assume all Vastu texts prescribe identical rules. For example, traditional sources can differ on kitchen placement and house grids. Store the source and regional tradition behind each rule instead of hardcoding one universal answer.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://pustakalaya-org.github.io\&sz=32)

Pustakālaya+1



### **3. How to convert raw data into project data**

I recommend JSON files initially. This will make the project easy to expand.

Example: `data/vastu_rules.json`

```
[
  {
    "room": "Kitchen",
    "preferred_direction": "South-East",
    "alternative_direction": "North-West",
    "rule": "Traditional Agni corner association",
    "source": "Vastu reference",
    "tradition": "General",
    "confidence": "Needs source verification"
  },
  {
    "room": "Master Bedroom",
    "preferred_direction": "South-West",
    "rule": "Traditional room placement",
    "source": "Vastu reference",
    "tradition": "General",
    "confidence": "Needs source verification"
  },
  {
    "room": "Prayer Room",
    "preferred_direction": "North-East",
    "rule": "Traditional Ishan corner association",
    "source": "Vastu reference",
    "tradition": "General",
    "confidence": "Needs source verification"
  }
]
```

These are initial traditional-rule examples, not building regulations or scientifically established effects.

## **4. Existing open-source code to learn from**

You don't need to build the entire floor-plan engine from scratch.

[GitHub - ekymo/homeRoughEditor: Floorplan editor SVG to create houseplan and homeplan with Javascript for client · GitHub](https://images.openai.com/static-rsc-4/CVpH37GeEgCSty0exLT8SrIrujevdfugIL8fUIhwzuPoMTkfsS4LMJb2-HStMr82wa1l6x2tP_m4XoLmxWl7Uh7-wZeuCSHbsNo5xKcw4eJVZXVuMLqjEaERA9J2aoQdCfIq6KS1TkxBoMFDdQPh1Vxk0BVFOSYDIGrhk3ELwNs?purpose=inline)

**1. Floorplan Editor**

[GitHub repository](https://github.com/armedad/floorplan-editor?utm_source=chatgpt.com)

Python-based floor-plan editing, JSON layouts and SVG/PNG rendering. A useful starting point for the drawing engine.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



**2. Sweet Home 3D**

[GitHub repository](https://github.com/SweetHome3D/SweetHome3D?utm_source=chatgpt.com)

Study room layouts, furniture positioning and 2D/3D home visualization.

[GitHub - iancometa/floorplan-canvas: This is a simple floorplan canvas using Konva and ReactJS](https://images.openai.com/static-rsc-4/NIfIW7dXNGaGwY9bPwd5QoKu-1_Iz-3CFfhwUjsjJpN5jLuv_byjaaKnv5VPTJsa4CLQ1m0ufRUdjOyCNckjx1aisw2HwzHGZlnz7JbXVrWXJ6SBl2TKSomghd7bhFnOx0E12UaC5BArG0mvlSck8nP0EjvPROEkHPorSKMGoTM?purpose=inline)

**3. React Konva**

[GitHub repository](https://github.com/konvajs/react-konva?utm_source=chatgpt.com)

Useful for developing an interactive browser-based house designer.

## **5. Recommended technology stack**

| Component          | Technology                         |
| ------------------ | ---------------------------------- |
| Frontend           | React.js                           |
| Drawing engine     | Konva.js                           |
| Backend            | Python + FastAPI                   |
| Vastu rules        | JSON + Python                      |
| Database           | PostgreSQL                         |
| 2D visualization   | SVG / Canvas                       |
| 3D visualization   | Three.js                           |
| AI recommendations | Python-based rule engine initially |

## **6. README.md – Ready for GitHub**

Here is the initial README document for your repository.

# 🏡 VastuHome – Indian Traditional Vastu House Planner

**Design Your Dream Home with Indian Traditional Vastu Principles**

VastuHome is an open-source project designed to help people plan and visualize their dream houses using traditional Indian Vastu Shastra principles combined with modern architectural design.

The application will allow users to enter their plot dimensions, choose their preferred house configuration, arrange rooms and receive Vastu-based suggestions.

## 🎯 Project Objectives

- Design houses according to plot dimensions.
- Apply traditional Indian Vastu Shastra principles.
- Recommend suitable room positions and directions.
- Support different house configurations and floor plans.
- Generate interactive 2D floor plans.
- Explore 3D house visualization.
- Provide explanations and references for every Vastu recommendation.
- Consider regional Indian architectural traditions.

## ✨ Planned Features

### 1. Plot Configuration

- Plot length and width.
- North direction and plot orientation.
- Road location and entrance.
- Plot shape and available area.

### 2. Room Configuration

- Living room
- Master bedroom
- Children's bedroom
- Kitchen
- Prayer room (Puja Ghar)
- Bathroom and toilet
- Dining room
- Staircase
- Parking and garden

### 3. Vastu Recommendation Engine

- Vastu Purusha Mandala.
- Eight directions and their traditional associations.
- Room placement recommendations.
- Main entrance suggestions.
- Kitchen and bedroom placement.
- Water source and staircase placement.

### 4. House Visualization

- Interactive 2D floor-plan designer.
- Room resizing and positioning.
- Doors and windows.
- Furniture placement.
- Future 3D visualization.

## 🛠️ Technology Stack

- Frontend: React.js
- Backend: Python / FastAPI
- Drawing: Konva.js
- Database: PostgreSQL
- Rule Engine: Python + JSON
- Visualization: SVG, Canvas and Three.js

## 📚 Data Sources and References

The project will use historical architectural literature, publicly available research and verified architectural references.

Primary references:

1. Brihat Samhita – Varahamihira.
2. Mayamata – Traditional Indian architecture.
3. Manasara – Indian architectural science.
4. Samarangana Sutradhara – King Bhoja.
5. Aparajitaprccha – Western Indian architectural traditions.

Additional resources:

- IGNCA: [https://ignca.gov.in/](https://ignca.gov.in/)
- Wisdom Library: [https://www.wisdomlib.org/](https://www.wisdomlib.org/)
- OpenStreetMap: [https://www.openstreetmap.org/](https://www.openstreetmap.org/)
- GOBS India: [https://gobs.aeee.in/](https://gobs.aeee.in/)

All extracted Vastu rules should retain their original source, chapter or verse where available, regional tradition and verification status.

## 📁 Project Structure

```
vastu-home-planner/
├── README.md
├── data/
│   ├── vastu_rules.json
│   ├── directions.json
│   └── room_preferences.json
├── src/
│   ├── app.py
│   ├── vastu_engine.py
│   ├── house_planner.py
│   └── floor_plan.py
├── frontend/
├── assets/
├── tests/
└── docs/
```

## 🚀 Development Roadmap

- Collect traditional Vastu literature.
- Build a structured Vastu knowledge database.
- Develop the Vastu recommendation engine.
- Create plot configuration functionality.
- Develop an interactive 2D floor-plan designer.
- Integrate room placement recommendations.
- Add 3D house visualization.
- Support multiple Indian architectural traditions.
- Test and validate recommendations.

## 🤝 Contributions

Developers, architects, researchers, Sanskrit scholars and Vastu experts are welcome to contribute.

We encourage contributions in:

- Traditional architectural research.
- Vastu knowledge and data collection.
- Software development.
- UI/UX design.
- 2D and 3D visualization.

## ⚠️ Disclaimer

This project presents traditional Vastu principles for educational and design exploration. Vastu recommendations are not scientific guarantees. They should not replace structural engineering, building codes, local regulations, climate considerations or professional architectural advice.

## 📜 License

MIT License (subject to the licensing terms of incorporated datasets and third-party resources).

---

**Let's combine Indian architectural heritage with modern technology to design better homes.**

## **7. Where will your project code be available?**

There are two different things:

- **Existing source code:** The repositories linked in Section 4 are already available on GitHub.
- **Your VastuHome code:** This is a proposed new project. It does not yet have a published GitHub repository.

You can create it here:

[**Create a new GitHub repository**](https://github.com/new?utm_source=chatgpt.com)

Repository name: `vastu-home-planner`

Choose Public if you want the community to contribute.

## **8. My additional suggestions for making this project special**

I would add five advanced features over time:

1. **Vastu Compass:** Automatically divide the plot into eight directions and the centre, using its actual orientation.
2. **Automatic House Designer:** User enters plot dimensions, number of bedrooms and other requirements; the application generates alternative floor plans.
3. **Vastu Score:** Evaluate each design against selected traditional rules and explain the score rather than presenting it as an absolute measure.
4. **Regional Vastu:** Allow users to select Gujarati, Rajasthani, South Indian and other architectural traditions.
5. **AI House Assistant:** Users describe their dream home in natural language, and the system converts their requirements into a proposed layout.

[Denah Rumah India: Konsep Tata Ruang & Inspirasi](https://images.openai.com/static-rsc-4/DWjeWVMPRHn3s7jLFzmemsSIv7sVZaIXYgEus_3IrDpKi9tWzVcbbFyYIsRQy__1EqtK5p6_JQOKDJsWJQwP-sOZ9ozGsDJqN1NEkUURWVAVsvqMyiJFhSts0qAT-uFNKkhl6T7roi9ei1awfVdZDJOMNVTsFGU_iy8DwNLpMEA?purpose=inline)

[Chitradurga Residential Architectural Designing Services](https://images.openai.com/static-rsc-4/DYblcvtOaRj-ZX32DQ9Yztw_MK92MzVk8GYtXlHmpDuiyc_pO64oI3FBLffdBtNieNh9dqeJezpi5HqzLA9FCEZMBCkUhwX_BcBrGu6TQbwX_Z_t5KtXd5FTuFxcDYNfKsWPRT9fOduTsRYVeVwpiToZZU5itfkEDue0FkQ6x9A?purpose=inline)

[Vastu Purusha Mandala Architecture | MyVaastu](https://images.openai.com/static-rsc-4/ibGbp3CZ802FvWQu7vddVmFnyq73m4xifmP6xcfBP0e9ieRrN346III8NZhXpUnodjw7GZKT8SqgD4s1TjU1eBn19WShMgKCNyfa1EJApx1W-NUlCKN81kPcEkHzEF4-du1Ecl1R1yq46guRya92lzBC8QDCkfgFmT35ULSwbmc?purpose=inline)

16

**My strongest recommendation:** Build the Vastu knowledge database first, followed by the rule engine and then the visual house designer. This will make the project more than just another floor-plan drawing application.

I can next develop the actual working starter code for this GitHub project, including the Python Vastu engine, JSON database and interactive house-planning interface.
