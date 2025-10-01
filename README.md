# quantum_romnlp_models
Quantum-Classical Romanian Parser
This repository contains the code and toy model artifacts accompanying the paper  
*"Hybrid Quantum-Classical Parsing for Historical Romanian"*.

---

## Installation

You will need:
- python >= 3.9  
- torch >= 2.0  
- qiskit >= 0.45  
- pennylane >= 0.33  

Clone and install requirements:

```bash
git clone https://github.com/example/quantum-romanian-parser.git
cd quantum-romanian-parser
pip install -r requirements.txt

Usage
1. Load the models
import torch, json
from torch import nn

# Load classical config
with open("classical_config.json") as f:
    classical_cfg = json.load(f)

# Load quantum config
with open("quantum_config.json") as f:
    quantum_cfg = json.load(f)

# Load checkpoint
model = torch.load("quantum_parser.pt", map_location="cpu")
print("Model loaded successfully")

2. Run parsing on a sentence
sentence = "scrisă cartea de mână preotului"
# pseudo function
pred = model.parse(sentence)
print(pred)

Expected toy output:
Tokens: [scrisă, cartea, de, mână, preotului]
POS:    [VERB, NOUN, ADP, NOUN, NOUN]
Arcs:   [(scrisă → preotului), (scrisă → cartea), (cartea → mână)]
Evaluation

To reproduce evaluation:
python evaluate.py --checkpoint quantum_parser.pt --data sample_test.conllu

Expected toy results (results.json):

{
  "tagging_accuracy": 0.91,
  "f1_score": 0.88,
  "las": 0.83,
  "uas": 0.87
}

