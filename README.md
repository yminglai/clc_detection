# CLC Detection

This project focuses on detecting Close Loop Communication (CLC) in text data using Large Language Models (LLMs). The dataset used is from the paper [Close Loop Communication: A Dataset and Benchmark](https://aclanthology.org/2025.findings-naacl.61.pdf), presented at NAACL 2025.

## Features
- Data preprocessing and formatting for CLC dataset
- LLM-based model training and evaluation
- Inference scripts for CLC detection
- Visualization and analysis tools

## Getting Started

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/yminglai/clc_detection.git
   cd clc_detection
   ```
2. (Optional) Create and activate a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Dataset
Download the CLC dataset from the [NAACL 2025 paper](https://aclanthology.org/2025.findings-naacl.61.pdf) or follow instructions in the `data/` folder to obtain and preprocess the data.

### Usage
- Use scripts in the `scripts/` folder for training, evaluation, and inference with LLMs.
- Example commands and usage instructions are provided in the respective script files.

## Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## Contact
For questions or support, contact [yminglai](mailto:yminglai@example.com).
