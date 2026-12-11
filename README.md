# Fusion 360 Parametric Build System

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Fusion 360](https://img.shields.io/badge/Fusion%20360-API-orange.svg)](https://www.autodesk.com/products/fusion-360/)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20DB-green.svg)](https://www.trychroma.com/)

A proof-of-concept system for AI-assisted CAD modification. It converts natural language instructions into parametric updates in Autodesk Fusion 360 using large language models and a vector database of Fusion 360 API examples.

Developed during an internship at Philips India Ltd., under the guidance of Prof. Amber Srivastava (IIT Delhi) and Dr. Amar Banerjee (Philips India Ltd.).

## Overview

The project explores how natural language processing can streamline CAD workflows by automating simple parametric changes. Instead of editing a model manually, the user provides a text instruction, which the system converts into an executable Fusion 360 script.

Key capabilities:

- **Natural language to JSON:** converts plain English instructions into structured JSON commands.
- **Semantic code retrieval:** retrieves relevant Fusion 360 API examples from a ChromaDB vector database.
- **Code generation:** generates Fusion 360 Python scripts with Qwen2.5-Coder.
- **Parametric editing:** supports basic geometric operations such as cylinder creation and dimension changes.

## System Architecture

```
Text instruction -> JSON parser -> Vector search -> Code generator -> Fusion 360 script
```

1. **Input:** the user provides an instruction, e.g. "create a cylinder diameter 40mm height 60mm".
2. **JSON conversion:** the instruction is parsed into a structured JSON command.
3. **Retrieval:** relevant Fusion 360 API examples are retrieved from the vector database.
4. **Code generation:** the LLM generates an executable Python script conditioned on the retrieved examples.
5. **Execution:** the script runs in Fusion 360 and performs the CAD operation.

Current scope:

- Basic geometric edits (extrude, cut, simple parametric updates)
- One script executed per operation
- Not designed for complex assemblies

## Installation

### Prerequisites

- Python 3.8 or higher
- [Autodesk Fusion 360](https://www.autodesk.com/products/fusion-360/) with Python scripting enabled
- [Ollama](https://ollama.ai/) for running models locally

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/sid0nair/parametric-cad-generator.git
   cd parametric-cad-generator
   ```

2. Install Python dependencies:
   ```bash
   pip install chromadb requests
   ```

3. Start Ollama and pull the required models:
   ```bash
   ollama serve
   ollama pull qwen2.5-coder:7b
   ollama pull gemma:4b
   ```

4. Initialize the vector database:
   ```bash
   cd "paramteric build/updation_pipeline/database_builder"
   python vector_db_setup.py
   python add_code.py
   ```

## Usage

Run the full pipeline:

```bash
cd "paramteric build/updation_pipeline/qwen_bot"
python integrated_fusion_generator.py
```

### Example

Input:

```
create a cylinder diameter 40mm height 60mm
```

Generated JSON:

```json
{
  "part": "cylinder",
  "parameter": "diameter",
  "new_value": 40,
  "unit": "mm",
  "height": 60
}
```

Result: Fusion 360 executes the generated script and creates the specified cylinder.

### Supported Operations

- Creating basic shapes (cylinders, boxes)
- Modifying parametric dimensions
- Creating simple holes and changing their diameters

## Project Structure

```
parametric-cad-generator/
├── paramteric build/
│   └── updation_pipeline/
│       ├── database_builder/
│       │   ├── vector_db_setup.py             # Initializes ChromaDB
│       │   ├── add_code.py                    # Adds code examples to the database
│       │   ├── quick_add.py                   # Utility for adding individual snippets
│       │   └── view_database.py               # Searches and inspects database contents
│       ├── qwen_bot/
│       │   ├── text_2_JSON.py                 # Natural language to JSON converter
│       │   ├── qwen_coder_bot.py              # JSON to Fusion 360 code generation
│       │   ├── integrated_fusion_generator.py # End-to-end pipeline
│       │   └── test.py                        # Basic validation tests
│       └── chromaDB/                          # Persisted vector database
├── STL_to_voxel.ipynb
├── diffusion_modelling.ipynb
├── wala_implement.ipynb
├── pais.py
└── README.md
```

## Core Components

### Text-to-JSON Parser (`text_2_JSON.py`)

Converts natural language instructions into structured JSON for downstream processing.

- Input: `change cylinder diameter to 25mm`
- Output: `{"part": "cylinder", "parameter": "diameter", "new_value": 25, "unit": "mm"}`

### Vector Database (`database_builder/`)

A ChromaDB store of Fusion 360 API code snippets that supports semantic search for relevant examples.

### Code Generator (`qwen_coder_bot.py`)

Uses Qwen2.5-Coder to convert JSON instructions into executable Fusion 360 Python API code, with error handling and retry logic.

### Integrated Pipeline (`integrated_fusion_generator.py`)

Combines the components above into a single Fusion 360-compliant script that runs the full workflow from natural language input to CAD execution.

## Limitations

This is a proof-of-concept prototype:

- Limited to basic geometric features; not suitable for complex assemblies
- Small vector database populated with manually added examples
- Basic error handling without advanced recovery
- One script per operation, due to Fusion 360 runtime restrictions

## Future Work

- Expand the vector database with comprehensive Fusion 360 API examples
- Support complex assemblies and constraints
- Add advanced error recovery and validation
- Support multi-step operations
- Integrate with CAD file version control
- Provide a web interface

## Acknowledgements

This project was developed during an internship at Philips India Ltd., under the guidance of:

- Prof. Amber Srivastava, IIT Delhi
- Dr. Amar Banerjee, Scientist, AI Innovation, Philips India Ltd.

The approach is inspired by Adaptive RAG for CAD (Neil Patel, 2025) and explores its adaptation to real-world parametric CAD updates.

## License

This project is part of academic research conducted at IIT Delhi and Philips India Ltd.
