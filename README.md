# Readme.md

Lumina-Logic is an AI-driven navigation engine that prioritizes human safety over travel speed. Unlike traditional GPS, our system calculates routes based on real-time environmental factors such as lighting, business activity, and community feedback.

The Core Idea:
Current maps focus on the "fastest" route, often leading users through dark, isolated alleys. Lumina-Logic uses a Temporal Weighting Engine to steer users toward well-lit, active corridors, ensuring that "getting home safely" is never left to chance.

Technical Stack =
Language: Python 3.x
Geospatial Data: OSMnx (OpenStreetMap)
Graph Logic: NetworkX (Dijkstra’s Algorithm with custom weights)
UI Framework: Streamlit
AI/ML: Scikit-Learn (for user feedback optimization)

We represent each street segment as an object that dynamically updates its "cost" based on the system clock:
  SafetyCost = Distance x (1 + Lightweight + Activityweight)
LightingWeight: High if highway=street_lamp is absent.ActivityWeight: Increases after opening_hours of nearby businesses.
