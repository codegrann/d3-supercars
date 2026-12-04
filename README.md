# Super Spec
Super Spec is an interactive web application that visualizes performance car metrics and explores brand relationships. Built with React and TypeScript and powered by D3.js, the app offers:

- A scatter plot for real-time comparison of car metrics (e.g., horsepower, torque) with customizable axes.
- Detailed data point information on hover, displayed in a responsive table.
- A circular packing visualization that dynamically clusters car models by brand using D3.js force simulation.

# Table of Contents
- Prerequisites.
- Installation.
- Running the Application.
- License.

# Prerequisites
Before you begin, ensure you have the following installed:
- [Node.js](https://nodejs.org/en/download)

# Installation
Clone the repository and set up your virtual environment:

1. Clone the repository:
```bash
git clone git@github.com:codegrann/d3-supercars.git
```
***OR***
```bash
git clone https://github.com/codegrann/d3-supercars.git
```
```bash
cd d3-supercars
```

2. Install dependencies:
Run the following commands to install all required packages
```bash
npm install
npm i d3
npm i @types/d3
```

# Running the Application.

1. To launch the app locally, run:
```bash
npm run start
```
Once the development server starts, open your browser and go to:
```bash
http://localhost:3000/
```

# License.
This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).
