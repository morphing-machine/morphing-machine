# Morphing-Machine
A machine that can morph into many types of machines.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Morph into a Criticizing-Machine!" \
  | uvx morphing-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install morphing-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
morphing-machine -a multilogue.txt
```
Or:
```bash
morphing-machine multilogue.txt > response.txt
```
Or:
```bash
morphing-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import morphing_machine
```
