# FEM Bridge Design MATLAB App

This repository contains a MATLAB App Designer project developed for a finite element methods course project. The app supports bridge/truss structure modeling, finite element analysis, and iterative bridge design evaluation.

The project focuses on designing a bridge structure with low displacement and reasonable structural weight. The design objective used in the original project combines maximum displacement and total weight, encouraging designs that are both stiff and lightweight.

## Project Overview

The project explores finite element analysis for 2D truss-like bridge structures. Different bridge geometries were tested by modifying node positions and element connections. The resulting structures were evaluated based on displacement, stress distribution, total weight, and an objective function.

The repository includes:

- MATLAB App Designer GUI
- Example bridge design file
- Example model/state files
- Original project report
- Demo video
- Resource images used by the app

## Repository Structure

- app/fem_bridge_design_app.mlapp: MATLAB App Designer GUI
- examples/example_design.txt: Example bridge design input
- examples/example_model.mat: Example model file that can be loaded into the GUI
- examples/EL.mat: Element connectivity list used by the app
- examples/ENL.mat: Extended node list used by the app
- examples/model_info.mat: Saved model/result state used by the app
- docs/ME362_PR2_Report.pdf: Original project report
- media/fem_project_demo.mp4: Demo video of the project
- resources/: Image resources used by the app

## How to Run

Open MATLAB and set the repository root as the current working directory.

Then open:

app/fem_bridge_design_app.mlapp

You can run the app from MATLAB App Designer or open it directly in MATLAB.

To reproduce the example results, load:

examples/example_model.mat

or use the example design file:

examples/example_design.txt

The app may also use the provided example state files in the examples folder.

## Project Background

This project was developed for ME 362: Finite Element Methods. The task was to design a bridge structure with minimum possible displacement and weight. Several bridge geometries were tested iteratively, and the final design was selected based on the objective function.

The original project report documents the design trials, changes in node positions and element connectivity, and the resulting effects on displacement, stress, weight, and objective value.

## Notes

This is an educational finite element methods project. It is intended to demonstrate bridge/truss modeling, MATLAB GUI development, and iterative structural design evaluation rather than serve as a production-level FEA package.

The included .mat files are example model/state files used by the MATLAB app. They do not contain personal data.

## Possible Improvements

- Refactor numerical routines into separate MATLAB functions
- Add clearer input/output documentation
- Add validation examples for simple truss structures
- Add export options for plots and result tables
- Add automated comparison between design iterations
- Add clearer installation and usage screenshots

## Author

Doga Ozbek
