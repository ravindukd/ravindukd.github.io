---
title: "AR Navigation System for UWUExpo 2025"
description: "Location-based and marker-based AR navigation for a university exhibition, built with Niantic VPS, Unity and ar.js."
date: "September 06 2025"
---
# AR Navigation System for UWUExpo 2025

An AR navigation system for visitors at the Uva Wellassa University exhibition, with two ways to find your way around.

## Location-based AR

We scanned locations with Niantic's Scaniverse app and uploaded them as meshes to use as a Visual Positioning System (VPS). We then downloaded the meshes through the geospatial browser and brought them into Unity, where we placed models where they belonged and built the app. At a scanned location, GPS and VPS load the right content in the right place.

About 80% of the university premises were captured as a 3D mesh, which can be reused in future projects.

We ran out of time to load multiple locations at once.

## Marker-based AR

For the web version we used ar.js. Markers placed near the exhibition halls show the nearest stalls, a full map and a few hidden easter eggs when scanned. We also made a small box covered in markers, so visitors could hold it and try the navigation by hand.

As the number of halls grew, so did the model size, and loading got slower.

## Technologies Used

- **Unity**
- **Niantic SDK, Scaniverse and VPS**
- **ar.js**
- **JavaScript**
