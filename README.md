# Smart Home / IoT Ontology (OWL 2)

This repository contains a small **OWL 2** ontology for a **Smart Home / IoT** scenario, created and tested in **Protégé**.

## What this ontology models
- **Home** and **Room** (home structure)
- **Person** (people living in the home)
- **Device** with specialisations: **Sensor**, **Actuator**, **Appliance**
- **Observation** (sensor readings with value + time)
- **AutomationRule** (conceptual link between trigger sensor and actuator action)

## Suggested repository structure
```text
smart-home-iot-ontology/
├─ README.md
├─ REQUIREMENTS.md
├─ ontology/
│  ├─ smart-home-iot.ttl
│  └─ smart-home-iot.owl
└─ docs/
   └─ competency-questions.md
```

## Files
- `ontology/smart-home-iot.ttl` — main ontology in Turtle (easy to read)
- `ontology/smart-home-iot.owl` — same ontology exported from Protégé (RDF/XML)

## Open in Protégé
1. Open **Protégé**.
2. **File → Open…**
3. Select `ontology/smart-home-iot.ttl` (or `ontology/smart-home-iot.owl`).

## Run the reasoner (consistency check)
1. **Reasoner → HermiT → Start reasoner**
2. Go to **Entities → Classes**
3. Switch to **Inferred** view (if available) and expand **owl:Nothing**:
   - `owl:Nothing` existing is normal.
   - It is a problem only if your domain classes appear under `owl:Nothing` (unsatisfiable).

## Export the final .owl file
1. **File → Save As…**
2. Choose **RDF/XML Syntax**
3. Save as `smart-home-iot.owl`

## Submission info
- **Student:** Umar Aziz (VR536537)  
- **Course:** Knowledge Representation  
- **Professor:** Matteo Cristani  
- **University:** Università degli Studi di Verona
