
# Graph Signal Processing on 3D Meshes

## Overview
This project implements Graph Signal Processing (GSP) techniques on 3D triangular meshes.
A 3D mesh is modeled as a graph where vertices represent nodes and mesh connectivity defines edges.
Spectral analysis is performed using the Graph Laplacian, enabling Fourier analysis and filtering
of signals defined on irregular geometric domains.

## Motivation
Classical signal processing techniques assume signals are defined on regular grids.
However, 3D geometric data such as meshes are irregularly sampled.
Graph Signal Processing provides a principled framework to extend spectral analysis
and filtering to such non-Euclidean domains.

## Methods
The following steps are implemented:

- Construction of a graph from mesh connectivity
- Combinatorial Graph Laplacian computation
- Graph Fourier Transform (GFT) using Laplacian eigen-decomposition
- Low-pass and High-pass spectral filtering
- Heat kernel (diffusion-based) filtering for multi-scale analysis

## Dataset
- Stanford Bunny (OBJ format)
- Vertices represent graph nodes
- Mesh edges define graph connectivity

## Project Structure
