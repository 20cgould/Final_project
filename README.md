# Final_project
Running the Project

1. Activate the Environment

source .venv/bin/activate

2. Configure Environment Variables

Make sure the existing .env file is present in the project directory.

3. Launch Jupyter Notebook

jupyter notebook

4. Run the Experiment

Open the project notebook and execute the cells in order.

The notebook will:

Load LibriSpeech train-clean-100.

Separate training and evaluation speakers.

Train models using 2, 5, and 10 speakers.

Evaluate each model using WER and CER.

Compare and visualize the results.

Note: A CUDA-compatible GPU is recommended.
