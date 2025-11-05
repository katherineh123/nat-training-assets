# Running the Build Your First Agent Notebook
Create a virtual environment.
```bash
python3 -m venv .venv
```

Activate the virtual environment and upgrade pip.
```bash
source .venv/bin/activate && pip install --upgrade pip
```

Install Jupyter, ipykernel, and gradio. These packages are: the interface for running the notebook, the kernel that runs Python code, and a package for quick chat UI creation, respectively. We will use gradio at the end of the notebook to create a UI for the agent we are building.
```bash
pip install jupyter ipykernel gradio
```

Register the virtual environment as a Jupyter kernel so you can select it in Jupyter.
```bash
python -m ipykernel install --user --name=venv-agent --display-name="Python (venv-agent)"
```

Launch the jupyter notebook.
```bash
jupyter notebook
```
You can access the notebook by going to the link that is displayed in your terminal.

Once inside, click on the kernel selection button at the top right corner (the button to the left of the small circle icon), and use the dropdown to select the "venv-agent" kernel we just registered. Now you're ready to run the notebook!

After finishing up the tutorial notebook, simply use Ctrl+C in the terminal to stop the server. You will be prompted to confirm yes/no. Once confirming, you can use the command `deactivate` to leave the `.venv`.
