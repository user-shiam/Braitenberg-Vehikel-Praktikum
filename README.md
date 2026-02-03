# Braitenberg Vehicles - Unreal Engine Implementation

This project is an Unreal Engine implementation of the concepts presented in Valentino Braitenberg's book, "Vehicles: Experiments in Synthetic Psychology." It provides a hands-on environment to explore the fascinating emergent behaviors of simple AI agents.

## About Braitenberg Vehicles

Valentino Braitenberg's "Vehicles" are a series of thought experiments that explore how simple mechanisms can produce complex, seemingly intelligent behaviors. The book describes a series of 14 vehicles, starting with a simple vehicle with a single sensor and motor, and gradually increasing in complexity. Each vehicle's behavior is a direct result of the interaction between its sensors and motors.

This project aims to recreate these vehicles in Unreal Engine, allowing users to observe and interact with them in a 3D environment.

## Project Structure

The project is organized as follows:

*   **/Content/BPV**: This directory contains the core Blueprints for the Braitenberg Vehicles.
    *   **/Content/BPV/Vehicle_1**: Implementation of Vehicle 1.
    *   **/Content/BPV/Vehicle_2**: Implementation of Vehicle 2.
    *   **/Content/BPV/Vehicle_3**: Implementation of Vehicle 3.
    *   **/Content/BPV/Vehicle_4**: Implementation of Vehicle 4.
*   **/Config**: Contains the project's configuration files.
*   **/Source**: Contains the project's C++ source code (if any).

## Getting Started

To get started with this project, you will need to have Unreal Engine installed.

1.  Clone the repository: `git clone <repository-url>`
2.  Install Git LFS: `git lfs install`
3.  Pull the LFS files: `git lfs pull`
4.  Open the `VehicleLab.uproject` file in Unreal Engine.

## Git LFS

This project uses Git LFS to manage large files, such as `.uasset` and `.umap` files. This helps to keep the repository size small and manageable.

The `.gitattributes` file is configured to use Git LFS for the following file types:

*   `*.uasset`
*   `*.umap`
*   `*.fbx`
*   `*.3ds`
*   `*.psd`
*   `*.png`
*   `*.mp3`
*   `*.wav`
*   `*.xcf`
*   `*.jpg`

Make sure you have Git LFS installed and configured correctly before cloning the repository.
