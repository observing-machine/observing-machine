# Observing-Machine
A machine that makes observations.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: What did you observe, machine?" \
  | uvx observing-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install observing-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
observing-machine -a multilogue.txt
```
Or:
```bash
observing-machine multilogue.txt > response.txt
```
Or:
```bash
observing-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import observing_machine
```
